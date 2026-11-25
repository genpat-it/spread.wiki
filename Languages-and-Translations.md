Currently, the available languages are English, French and Italian. The language is changed from the panel opened by the globe icon in the top bar, which shows the language in use and each language with its code. However, the application can be easily extended with new translations. If you would like to contribute, you can use the `en.js` or `it.js` file as a template from the `i18n` folder on [this repository](https://github.com/genpat-it/spread/tree/main/js/i18n) and translate the values.

For any information or support regarding this, please contact bionformatica@izs.it.

# Add a language

1. Create a new language file in `js/i18n` folder by using `en.js` or `it.js` as template and translate values.
2. List it in `js/i18n/languages-builder.js`
3. Pack language files in `languages.js` 

# Pack language files

To pack files we use [**packjs**](https://www.npmjs.com/package/packjs) npm library:

```bash
npm install --save-dev packjs
```

Then from `js` folder:

```bash
  packjs i18n/languages-builder.js languages.js
```

# Localized metadata

The metadata of a dataset can also be translated, by placing localized variants of the metadata file beside the default one: see [Load data](https://github.com/genpat-it/spread/wiki/Load-data#localized-metadata).
