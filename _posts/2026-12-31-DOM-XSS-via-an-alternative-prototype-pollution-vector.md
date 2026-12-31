---
title: "Prototype Pollution Lab 02 - DOM XSS via an Alternative Pollution Vector"
date: 2026-12-31 15:30:00 +0545
categories: [PortSwigger, Prototype Pollution]
tags: [prototype-pollution, dom-xss, dom-invader, portswigger, javascript, offensive-security, eval]
description: A second DOM prototype pollution lab, this time polluting with dot notation and landing the payload in an eval() sink instead of script.src.
image:
  path: /assets/images/portswigger/prototypePollution/lab-02/cover.png
  alt: "The eval() sink in searchLoggerAlternative.js"
---

This is Lab 02 in the prototype pollution series. If you haven't read the theory and the first lab yet, start there: [Prototype Pollution Lab 01](/posts/DOM-XSS-via-client-side-prototype-pollution/).

> **Platform:** PortSwigger Web Security Academy  **Category:** Client-Side  **Vulnerability:** Prototype Pollution to DOM XSS (via `eval`)

## The Big Picture

```text
Try the bracket payload → fails → try dot notation → pollution confirmed
→ Read searchLoggerAlternative.js → find the eval() sink
→ Pollute "sequence" → eval runs attacker-controlled code → Lab solved
```

## Step 1 - Opening the Lab

I opened the lab and started playing with it. Since this is DOM-based rather than server-side, the browser is the better place to test, not Burp's own tools.

## Step 2 - Finding the Source

My usual first payload didn't work this time:

```text
/?__proto__[search]=key
```

```javascript
// in console
Object.prototype.search
// undefined
```

![Bracket payload failing, Object.prototype.search returns undefined](/assets/images/portswigger/prototypePollution/lab-02/01-bracket-fails.png)
_Bracket notation: no pollution, `search` stays undefined_

`undefined` just means this particular payload didn't take, not that the lab is unpollutable. There's another way to reach `Object.prototype`, using dot notation instead of brackets:

```text
/?__proto__.search=key
```

This time the console showed:

```javascript
Object.prototype.search
// "key"
```

![Dot notation payload succeeding, Object.prototype.search returns "key"](/assets/images/portswigger/prototypePollution/lab-02/02-dot-notation-works.png)
_Dot notation gets through where brackets didn't_

Pollution confirmed, so now it's time to find the gadget.

## Step 3 - Finding the Gadget

A **gadget** is any property that the application reads without checking whether it actually exists, and then passes somewhere dangerous without sanitizing it. It's the bridge between "I can add properties to the prototype" and "I can run my own code."

In the **Sources** tab I found `searchLoggerAlternative.js`:

```javascript
async function logQuery(url, params) {
    try {
        await fetch(url, {method: "post", keepalive: true, body: JSON.stringify(params)});
    } catch(e) {
        console.error("Failed storing query");
    }
}

async function searchLogger() {
    window.macros = {};
    window.manager = {params: $.parseParams(new URL(location)), macro(property) {
            if (window.macros.hasOwnProperty(property))
                return macros[property]
        }};
    let a = manager.sequence || 1;
    manager.sequence = a + 1;

    eval('if(manager && manager.sequence){ manager.macro('+manager.sequence+') }');

    if(manager.params && manager.params.search) {
        await logQuery('/logger', manager.params);
    }
}

window.addEventListener("load", searchLogger);
```

![searchLoggerAlternative.js in the Sources tab, with the eval() line highlighted](/assets/images/portswigger/prototypePollution/lab-02/03-eval-sink-code.png)
_The eval() call that turns `sequence` into a gadget_

Walking through it in plain terms:

- `manager` is an object built fresh on every page load. It only ever gets a `params` property and a `macro` method — nothing called `sequence` is ever set directly on it.
- `let a = manager.sequence || 1;` reads `manager.sequence`. Since `manager` has no `sequence` of its own, JavaScript looks it up on its prototype chain — which is exactly where I can plant something.
- The real danger is the next line: `eval('... manager.sequence ...')`. The code builds a string and hands it straight to `eval()`, with `manager.sequence` concatenated into it as plain text, not as a safely-passed value.

That makes `eval()` the **sink**, and `sequence` the **gadget**, because it's a property the code trusts and inserts directly into code that gets executed.

## Step 4 - Exploiting It

```text
/?__proto__.sequence=alert(1)
```

What each part does:

| Part                    | What it does                                                             |
| ----------------------- | ------------------------------------------------------------------------- |
| `__proto__.sequence`    | Writes `sequence` onto `Object.prototype`, using dot notation this time   |
| `alert(1)`              | Not a value to display — it's a string that becomes part of the `eval`'d code |

Here's the key difference from Lab 01: in that lab, the gadget's value was *used* as a URL (`script.src = value`). Here, the gadget's value is *concatenated directly into a string that gets eval'd*. So instead of needing a `data:` URL trick, I can inject raw JavaScript as the value itself.

Once polluted, the vulnerable line effectively becomes:

```javascript
eval('if(manager && manager.sequence){ manager.macro(alert(1)) }');
```

![Console confirming Object.prototype.sequence holds the alert(1) payload](/assets/images/portswigger/prototypePollution/lab-02/04-sequence-polluted.png)
_`Object.prototype.sequence` now holds `"alert(1)"`, and `eval()` runs it on the next load_

The browser parses and runs that string as code, so `alert(1)` fires. The console also logs an uncaught syntax error from the same `eval()` call right after — that's expected, since on a second page load `manager.sequence` has already incremented into something that doesn't close its own parentheses cleanly. The error doesn't stop the alert; by the time it's thrown, `alert(1)` has already executed.

The lab was solved manually.

## Solving It with DOM Invader

1. Opened the lab in Burp's built-in browser.
2. Turned on DOM Invader and reloaded the page.
3. It found the prototype pollution source in the query string, this time via dot notation (`__proto__.property=value`).

   ![DOM Invader listing a prototype pollution source via dot notation](/assets/images/portswigger/prototypePollution/lab-02/05-dom-invader-source.png)
   _DOM Invader picks up the same dot-notation source_

4. Clicked **Scan for gadgets**.
5. It found the unsafe `eval` sink, reached through the `sequence` gadget, with the defense shown as "Not blocked."

   ![DOM Invader showing the eval sink reached through the sequence gadget](/assets/images/portswigger/prototypePollution/lab-02/06-dom-invader-eval-sink.png)
   _`eval` listed as a reachable sink, through `Object.prototype.sequence`_

6. Clicked **Exploit**, which opened a new tab with the payload already set, and the lab was solved.

## How Could This Be Fixed?

| Issue                                                   | Fix                                                                                   |
| -------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Query parameters are merged into objects unchecked        | Use an allowlist of keys; block `__proto__`, `constructor` and `prototype`             |
| `manager` inherits from `Object.prototype`                | Build it with `Object.create(null)` so it has no inherited properties at all           |
| User-influenced data is concatenated into an `eval()` string | Never build executable code from string concatenation; avoid `eval()` entirely        |

## Key Takeaways

- **A payload returning `undefined` isn't the end of the road.** Dot notation (`__proto__.key=value`) can succeed where bracket notation fails, and vice versa, depending on how the app parses the query string.
- **Not every gadget feeds a URL.** Here the gadget's value was concatenated straight into a string passed to `eval()`, so the payload was raw JavaScript, not a `data:` trick.
- **`eval()` on anything touching user input is close to an automatic sink.** If you see it, go straight for what properties are concatenated into the string.
- **Read the full chain, not just one line.** The interesting part wasn't `manager.sequence || 1` alone — it was following that same property into the `eval()` call two lines later.

---

> *Happy Hacking!*
>
> **Writeup by:** Rabin Gaire
>
> **Challenge:** PortSwigger - DOM XSS via an alternative prototype pollution vector | Dec 31st, 2026