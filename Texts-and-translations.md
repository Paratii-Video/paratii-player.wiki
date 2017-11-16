All texts in the templates should be marked for translation, i.e. they should be like this:

    {{_ "Click on this button" }}
    {{_ "button-text-on-foo-form" }}

While in the `.js` files you can use: 

    _("text-to-translate")
    _("Welcome to the club")

There is a file `/i18n/en.i18n.json` that contains the translations of these phrases:

    { 
      "text-to-translate": "This is the translated text that the user will see if he speaks english",
      "Click on this button: "Click more on this button!"
    } 

**TODO:** phrases with place holders