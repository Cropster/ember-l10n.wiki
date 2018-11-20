By default, ember-l10n assumes your locale files are fingerprinted in production environment. 
This requires you to add this to `ember-cli-build.js`:

```js
// ember-cli-build.js
let env = process.env.EMBER_ENV || 'development';

let app = new EmberAddon(defaults, { 
  // ... other options... 
  fingerprint: {
    enabled: env === 'production',
    generateAssetMap: true,
    fingerprintAssetMap: true,
    // We need to add json to the fingerprinted extentions
    extensions: ['js', 'css', 'png', 'jpg', 'gif', 'map', 'svg', 'json']
  }
});
```

This uses [ember-cli-ifa](https://github.com/RuslanZavacky/ember-cli-ifa/) to get the asset map, in order to get the fingerprinted locale files.

## Deactivating fingerprinting
If you want to completely turn off fingerprinting, add this to your `config/environment.js`:

```js
// config/environment.js
let ENV = {
  ifa: { enabled: false }
};
```

It will then load the locales normally from e.g. `/assets/locales/en.json`.