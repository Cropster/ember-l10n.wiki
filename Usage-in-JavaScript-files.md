The provided `l10n` helper can be used to translate strings in your JavaScript files:

```js
export default Component.extend({
  l10n: service()
});
```

## Singular translations:

The `t` method provides gettext singularization for message ids. Placeholders can be provided as a hash, as the second argument.

```js
l10n.t('Your current role: {{role}}', { role: 'Administrator' });
```

If you have strings which are variables (e.g. enums), you can also use the tVar method: `l10n.tVar(myVariable)`. It works the same way as the t method, but it will be ignored by the gettext parser.

## Plural translations:

The `n` method provides gettext pluralization for message ids. It takes singular and plural message ids as well as actual amount as arguments. All placeholders can be provided as a hash, as the last argument.

_Short version:_

```js
l10n.n("{{count}} apple", "{{count}} apples", count);
```
### With placeholders:

```js
l10n.n( 
  "{{customCount}} apple from shop {{shopName}}", 
  "{{customCount}} apples from shop {{shopName}}", 
  countProperty, 
  { customCount: 5, shopName: 'My shop' }
);
```

## Contextual translations:
To support contextual translations, there exist both `pt` and `pn` methods, which accept a context as 2nd or 4th parameter:

```js
l10n.pt("user" "MY_CONTEXT");
```

```js
l10n.pn("user", "users", countProperty, "MY_CONTEXT");
```

Please note: Both contextual methods also accept placeholders just as their non-contextual counterparts `t` and `n`.

## A note on template literals

While you _can_ use template literals for your translations, like this:

```js
l10n.t(`This is a text

with new lines!`);
```

you may not use any template literal placeholders in there - e.g. 
```js
l10n.t(`this is ${myMood}!`)`. 
```

Instead, you have to use gettext placeholders: 

```js
l10n.t(`this is {{myMood}}`, { myMood });
```