I.js is much simpler than i18n-js. On purpose, it is created to support only scoped translations and simple templates with mustaches. Users who need more complex solutions (support for pluralization; dates and numbers formatting; currencies; etc.) should use those instead.

That said, I.js is designed to be similar to i18n-js.

While in i18n-js, the resources must be placed inside its object **translations**; in I.js the resources must be placed inside its object **regional**. They both expose a function call "t"; that returns a translation, given a key. Optionally, they both support mustaches {{ }}.

```js
_.extend(I.regional, {
  "it": {
    "Hi": "Ciao"
  }
});

// is similar to:

_.extend(I18n.translations, {
  "it": {
    "Hi": "Ciao"
  }
});

```