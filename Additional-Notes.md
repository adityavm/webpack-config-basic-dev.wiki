# ESLint Configuration

ESLint will need a config. A useful version should have the following in it:

```javascript
module.exports = {
  extends: "airbnb-base",                           // a good set of base rules to extend
  plugins: ["react"],                               // react specific rules
    ...
    "import/extensions": "never",                   // to not need extensions
    "import/no-extraneous-dependencies": "never",   // to allow local modules
  },
  settings: {
    "import/resolver": {
      webpack: true,                                // use webpack's resolve list
    }
  },
  parserOptions: {
    sourceType: "module",                           // allow 'import' & 'export'
    ecmaFeatures: {
      jsx: true
    }
  },
  ...
};
```

The above needs the following extra dependencies:

```shell
eslint-config-airbnb-base
eslint-import-resolver-webpack
eslint-plugin-import
eslint-plugin-react
```