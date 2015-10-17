The I.js library has no opinion about how the regional settings are loaded. The only important thing, is that the **I.regional** object must be extended with the desired languages. The keys of the I.regional object must match the **I.locale** value. So, for example, if I.locale == "en-US"; when calling the translate function I.t, the resources are taken from I.regional["en-US"].

If not possible, I.js displays user friendly error messages.

Generally, the best approach is to organize the regional settings in different files, related to different cultures. For example: a file
* /scripts/locale/en-us.js for EN-US
* /scripts/locale/en-gb.js for EN-GB
```js
// /scripts/locale/en-gb.js
_.extend(I.regional, {
  "en-GB": {
    "vocabulary": {
      "color": "colour"
    } 
  }
});
```
And in another file:
```js
// /scripts/locale/en-us.js
_.extend(I.regional, {
  "en-GB": {
    "vocabulary": {
      "color": "color"
    } 
  }
});
```