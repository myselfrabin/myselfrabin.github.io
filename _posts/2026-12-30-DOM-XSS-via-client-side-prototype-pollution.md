---
title: "DOM XSS via client-side prototype pollution - PortSwigger Labs"
date: 2026-12-30 18:00:00 +0545
categories: [PortSwigger, Prototype Pollution]
tags: [prototype-pollution, dom-xss, dom-invader, portswigger, javascript, offensive-security]
description: Prototype pollution basics, then solving a DOM XSS lab manually and again with DOM Invader.
image:
  path: /assets/images/portswigger/prototypePollution/cover.png
  alt: "Illustration of prototype pollution leading to DOM XSS"
---

This post is where I collect my prototype pollution labs. First a little theory, then the practical part.

## What Is Prototype Pollution?

Most JavaScript objects inherit properties from another object called a **prototype**. For ordinary objects, that is `Object.prototype`.

**Prototype pollution** is a bug where an attacker can add properties to this shared prototype. Other objects then inherit them, unless they already have their own property with the same name.

```javascript
Object.prototype.isAdmin = true;   // polluted

let user = {};
console.log(user.isAdmin);         // true, though we never set it on user
```

You need three things to exploit it on the client side:

| Part       | Meaning                                                          |
| ---------- | ---------------------------------------------------------------- |
| **Source** | Input that lets you pollute the prototype, like the query string |
| **Gadget** | A property the app reads and uses in an unsafe way               |
| **Sink**   | Where it ends up and runs, like `script.src` or `innerHTML`      |

---

## Lab 01 - DOM XSS via Client-Side Prototype Pollution

> **Platform:** PortSwigger Web Security Academy  **Category:** Client-Side  **Vulnerability:** Prototype Pollution to DOM XSS

### The Big Picture

```text
Test the query string for pollution → Confirm in the console
→ Read the JavaScript → Find the transport_url gadget
→ Point script.src to a data: URL → alert() fires → Lab solved
```

### Step 1 - Finding the Source

As always, I opened the lab and started digging. Since this is DOM related, I did most of the work in the browser.

First I checked whether the app accepts a prototype property through the URL:

```text
/?__proto__[search]=key
/?__proto__.search=key
```

Then I opened the DevTools console and checked:

```javascript
Object.prototype.search
```

If it returns `key`, the pollution worked. If it returns `undefined`, that particular payload did not work, so it's worth trying other forms before giving up.

The bracket payload, `__proto__[search]=key`, worked.

![Console returning key for Object.prototype.search](/assets/images/portswigger/prototypePollution/01-source-console.png)
_Object.prototype.search returns "key", so the source is confirmed_

### Step 2 - Finding the Gadget

A **gadget** is any property that reaches a sink without proper filtering or sanitization.

I opened the **Debugger** tab in Firefox and read the JavaScript. In `searchLogger.js`, the `transport_url` property is used as the `src` of a new script.

```javascript
if (config.transport_url) {
    let script = document.createElement('script');
    script.src = config.transport_url;
    document.body.appendChild(script);
}
```

`config` has no `transport_url` of its own. So if I add one to `Object.prototype`, `config` inherits my value.

![searchLogger.js using transport_url as a script source](/assets/images/portswigger/prototypePollution/02-gadget-searchlogger.png)
_The gadget in searchLogger.js_

### Step 3 - Exploiting It

```text
/?__proto__[transport_url]=data:,alert(1);//
```

What each part does:

| Part                       | What it does                                        |
| -------------------------- | --------------------------------------------------- |
| `__proto__[transport_url]` | Adds `transport_url` to `Object.prototype`          |
| `data:`                    | A URL that carries its content inside itself        |
| `,`                        | Separates the (empty) media type from the content   |
| `alert(1);`                | The JavaScript that runs when the script loads      |
| `//`                       | Comments out anything the app might add after it    |

So the browser creates a script whose source is my own code. No external server is needed. In this lab `//` is optional, since nothing is added after the value, but it's a useful habit.

I read about the `data:` scheme in the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Schemes/data).

The alert popped up, and the lab was solved manually.

![Alert box showing 1 and the lab marked Solved](/assets/images/portswigger/prototypePollution/03-manual-alert-solved.png)
_Lab solved manually_

### Solving It with DOM Invader

The manual way takes time, so I also solved it with **DOM Invader**.

1. Opened the lab in Burp's built-in browser.
2. Turned on DOM Invader and its prototype pollution option, then reloaded the page.
3. DOM Invader found two sources in the query string: `__proto__[property]=value` and `constructor[prototype][property]=value`.
4. Clicked **Scan for gadgets**.
5. It found the `script.src` sink through the `transport_url` gadget.
6. Clicked **Exploit**. It opened a new tab with the payload already set, and the lab was solved.

![DOM Invader listing two prototype pollution sources](/assets/images/portswigger/prototypePollution/04-dom-invader-sources.png)
_Two sources found_

![DOM Invader showing the transport_url gadget reaching script.src](/assets/images/portswigger/prototypePollution/05-dom-invader-gadget.png)
_The transport_url gadget reaching script.src_

![Alert from the payload generated by DOM Invader](/assets/images/portswigger/prototypePollution/06-dom-invader-solved.png)
_Solved with the generated payload_

### How Could This Be Fixed?

| Issue                                        | Fix                                                                               |
| -------------------------------------------- | --------------------------------------------------------------------------------- |
| Query keys are merged into objects unchecked | Use an allowlist of keys; block `__proto__`, `constructor` and `prototype`        |
| `config` inherits from `Object.prototype`    | Create it with `Object.create(null)` or use a `Map`, including for nested objects |
| `script.src` takes any value                 | Allow only trusted URLs and add a Content Security Policy                         |

### Key Takeaways

- **A source alone is not enough.** You also need a gadget that reaches a sink.
- **Read the JavaScript.** The gadget was visible in `searchLogger.js`.
- **Learn manually first, then use tools.** DOM Invader is much faster, and doing it by hand showed me what it was doing.

---

> *Happy Hacking!*
>
> **Writeup by:** Rabin Gaire
>
> **Challenge:** PortSwigger - DOM XSS via client-side prototype pollution | Dec 30th, 2026