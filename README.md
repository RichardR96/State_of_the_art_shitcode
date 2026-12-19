# 💩 State of the Art Shitcode.

[![State-of-the-art Shitcode](https://img.shields.io/static/v1?label=State-of-the-art&message=Shitcode&color=7B5804)](https://github.com/drylikov/State_of_the_art_shitcode)

This is a list of state-of-the-art shitcode principles your project should follow to call it a proper shitcode.

Every principle below is inverted advice. Follow them literally and your code becomes unmaintainable. Do the exact opposite and you get a surprisingly decent style guide. That's the whole point.

## Get Your Badge

If your repository follows the state-of-the-art shitcode principles, you may use the following badge:

[![State-of-the-art Shitcode](https://img.shields.io/static/v1?label=State-of-the-art&message=Shitcode&color=7B5804)](https://github.com/drylikov/State_of_the_art_shitcode)

Wear it as a badge of honor — or as a warning label.

Markdown source-code for the badge:

```markdown
[![State-of-the-art Shitcode](https://img.shields.io/static/v1?label=State-of-the-art&message=Shitcode&color=7B5804)](https://github.com/drylikov/State_of_the_art_shitcode)
```

## The Principles

1. [Name variables as if your code was already obfuscated](#p1)
2. [Mix variable and function naming styles](#p2)
3. [Never write comments](#p3)
4. [Always write comments in your native language](#p4)
5. [Mix formatting styles as much as possible](#p5)
6. [Put as much code as possible into one line](#p6)
7. [Fail silently](#p7)
8. [Use global variables extensively](#p8)
9. [Create variables you're never going to use](#p9)
10. [Don't specify types or do type checks](#p10)
11. [Keep an unreachable piece of code](#p11)
12. [Triangle principle](#p12)
13. [Mess with indentations](#p13)
14. [Don't lock your dependencies](#p14)
15. [Always name your boolean a `flag`](#p15)
16. [Long-read functions are better than short ones](#p16)
17. [Avoid covering your code with tests](#p17)
18. [Avoid code linters as hard as you can](#p18)
19. [Start your project without a README](#p19)
20. [Keep unnecessary code](#p20)

---

<a id="p1"></a>
### 💩 1. Name variables as if your code was already obfuscated

Fewer keystrokes, more time for you.

_Good 👍🏻_

```javascript
let a = 42;
```

_Bad 👎🏻_

```javascript
let age = 42;
```

<a id="p2"></a>
### 💩 2. Mix variable and function naming styles

Celebrate the difference.

_Good 👍🏻_

```javascript
let wWidth = 640;
let w_height = 480;
```

_Bad 👎🏻_

```javascript
let windowWidth = 640;
let windowHeight = 480;
```

<a id="p3"></a>
### 💩 3. Never write comments

No one is going to read your code anyway.

_Good 👍🏻_

```javascript
const cdr = 700;
```

_Bad 👎🏻_

Comments should explain the "why", not the "what". If the "what" isn't clear from the code, the code is probably too messy.

```javascript
// The number of 700ms has been calculated empirically based on UX A/B test results.
// @see: <link to experiment or to related JIRA task or to something that explains number 700 in details>
const callbackDebounceRate = 700;
```

<a id="p4"></a>
### 💩 4. Always write comments in your native language

If you've already violated the "No comments" principle, at least write your comments in a language different from the one you code in. If your native language is English, you may violate this principle.

_Good 👍🏻_

```javascript
// Write this comment in your native language.
// Bonus points if nobody else on the team speaks it.
toggleModal(false);
```

_Bad 👎🏻_

```javascript
// Hide modal window on error.
toggleModal(false);
```

<a id="p5"></a>
### 💩 5. Mix formatting styles as much as possible

Celebrate the difference.

_Good 👍🏻_

```javascript
let i = ['tomato', 'onion', 'mushrooms'];
let d = [ "ketchup", "mayonnaise" ];
```

_Bad 👎🏻_

```javascript
let ingredients = ['tomato', 'onion', 'mushrooms'];
let dressings = ['ketchup', 'mayonnaise'];
```

<a id="p6"></a>
### 💩 6. Put as much code as possible into one line

_Good 👍🏻_

```javascript
document.location.search.replace(/(^\?)/,'').split('&').reduce(function(o,n){n=n.split('=');o[n[0]]=n[1];return o},{})
```

_Bad 👎🏻_

```javascript
document.location.search
  .replace(/(^\?)/, '')
  .split('&')
  .reduce((searchParams, keyValuePair) => {
    keyValuePair = keyValuePair.split('=');
    searchParams[keyValuePair[0]] = keyValuePair[1];
    return searchParams;
  },
  {}
)
```

<a id="p7"></a>
### 💩 7. Fail silently

Whenever you catch an error, it is not necessary for anyone to know about it. No logs, no error modals, chill.

_Good 👍🏻_

```javascript
try {
  // Something unpredictable.
} catch (error) {
  // tss... 🤫
}
```

_Bad 👎🏻_

```javascript
try {
  // Something unpredictable.
} catch (error) {
  setErrorMessage(error.message);
  // and/or
  logError(error);
}
```

<a id="p8"></a>
### 💩 8. Use global variables extensively

Globalization principle.

_Good 👍🏻_

```javascript
let x = 5;

function square() {
  x = x ** 2;
}

square(); // Now x is 25.
```

_Bad 👎🏻_

```javascript
let x = 5;

function square(num) {
  return num ** 2;
}

x = square(x); // Now x is 25.
```

<a id="p9"></a>
### 💩 9. Create variables you're never going to use

Just in case.

_Good 👍🏻_

```javascript
function sum(a, b, c) {
  const timeout = 1300;
  const result = a + b;
  return a + b;
}
```

_Bad 👎🏻_

```javascript
function sum(a, b) {
  return a + b;
}
```

<a id="p10"></a>
### 💩 10. Don't specify types or do type checks if the language lets you get away with it

_Good 👍🏻_

```javascript
function sum(a, b) {
  return a + b;
}

// Having untyped fun here.
const guessWhat = sum([], {}); // -> "[object Object]"
const guessWhatAgain = sum({}, []); // -> 0
```

_Bad 👎🏻_

```javascript
function sum(a: number, b: number): ?number {
  // Covering the case when we don't do transpilation and/or Flow type checks in JS.
  if (typeof a !== 'number' && typeof b !== 'number') {
    return undefined;
  }
  return a + b;
}

// This one should fail during the transpilation/compilation.
const guessWhat = sum([], {}); // -> undefined
```

<a id="p11"></a>
### 💩 11. Keep an unreachable piece of code

This is your "Plan B".

_Good 👍🏻_

```javascript
function square(num) {
  if (typeof num === 'undefined') {
    return undefined;
  }
  else {
    return num ** 2;
  }
  return null; // This is my "Plan B".
}
```

_Bad 👎🏻_

```javascript
function square(num) {
  if (typeof num === 'undefined') {
    return undefined;
  }
  return num ** 2;
}
```

<a id="p12"></a>
### 💩 12. Triangle principle

Be like a bird — nest, nest, nest.

_Good 👍🏻_

```javascript
function someFunction() {
  if (condition1) {
    if (condition2) {
      asyncFunction(params, (result) => {
        if (result) {
          for (;;) {
            if (condition3) {
            }
          }
        }
      })
    }
  }
}
```

_Bad 👎🏻_

```javascript
async function someFunction() {
  if (!condition1 || !condition2) {
    return;
  }

  const result = await asyncFunction(params);
  if (!result) {
    return;
  }

  for (;;) {
    if (condition3) {
    }
  }
}
```

<a id="p13"></a>
### 💩 13. Mess with indentations

Avoid indentations since they make complex code take up more space in the editor. If you don't feel like avoiding them, just mess with them.

_Good 👍🏻_

```javascript
const fruits = ['apple',
  'orange', 'grape', 'pineapple'];
  const toppings = ['syrup', 'cream',
                    'jam',
                    'chocolate'];
const desserts = [];
fruits.forEach(fruit => {
toppings.forEach(topping => {
    desserts.push([
fruit,topping]);
    });})
```

_Bad 👎🏻_

```javascript
const fruits = ['apple', 'orange', 'grape', 'pineapple'];
const toppings = ['syrup', 'cream', 'jam', 'chocolate'];
const desserts = [];

fruits.forEach(fruit => {
  toppings.forEach(topping => {
    desserts.push([fruit, topping]);
  });
})
```

<a id="p14"></a>
### 💩 14. Don't lock your dependencies

Update your dependencies on each new installation in an uncontrolled way. Why stick to the past? Let's use cutting-edge library versions.

_Good 👍🏻_

```
$ ls -la

package.json
```

_Bad 👎🏻_

```
$ ls -la

package.json
package-lock.json
```

<a id="p15"></a>
### 💩 15. Always name your boolean value a `flag`

Leave your colleagues room to guess what the boolean means.

_Good 👍🏻_

```javascript
let flag = true;
```

_Bad 👎🏻_

```javascript
let isDone = false;
let isEmpty = false;
```

<a id="p16"></a>
### 💩 16. Long-read functions are better than short ones

Don't divide program logic into readable pieces. What if your IDE's search breaks and you can't find the necessary file or function?

- 10000 lines of code in one file is OK.
- 1000 lines of a function body is OK.
- Dealing with many services (3rd party and internal, plus some helpers, a hand-written database ORM and a jQuery slider) in one `service.js`? It's OK.

<a id="p17"></a>
### 💩 17. Avoid covering your code with tests

This is duplicate and unnecessary work.

<a id="p18"></a>
### 💩 18. Try as hard as you can to avoid code linters

Write code as you want, especially if there is more than one developer on the team. This is the "freedom" principle.

<a id="p19"></a>
### 💩 19. Start your project without a README

And keep it that way for the time being.

<a id="p20"></a>
### 💩 20. Keep unnecessary code

Don't delete the code your app doesn't use. At most, comment it out.

<a id="p21"></a>
### 💩 21. Name your files final_v2_REAL_final.js

Version control is for cowards. Keep every iteration in the same folder.

_Good 👍🏻_


Version control is for cowards. Keep every iteration in the same folder.

_Good 👍🏻_

---

## Contributing

Found a new principle in the wild? Open a PR.

- It must be real — something you've actually seen in production.
- It must be terrible.
- The _Bad 👎🏻_ example must be genuinely good code. That's the trap.

Clean, well-tested PRs promoting good practices will be closed. Wrong repository.

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Yes, the irony is intentional.

## Disclaimer

This is satire. Do the exact opposite of everything above. If your codebase already follows all 20 principles, this README is not a certificate — it's an intervention.

## License

[MIT](LICENSE) © 2026 [Denis Rylikov](https://github.com/drylikov)

---

*Remember: someone has to maintain this. That someone is future you.*
