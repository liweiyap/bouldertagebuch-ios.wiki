* [Storyboard configuration](https://novinfard.medium.com/make-your-ios-app-compatible-with-right-to-left-languages-in-swiftui-and-uikit-bdb164892ce3)
  * Already using leading/trailing constraints instead of left/right constraints
  * Already using natural alignment
* [Automatically detect if system language is RTL](https://stackoverflow.com/questions/11352342/ios-determine-if-device-language-is-right-to-left-rtl)
  * Not effective though, but user can select app language in device settings. If, for instance, Arabic or Hebrew are not amongst the supported languages of the app, then from the get-go, the user might be forced to use a default LTR language, and the layout will _not_ be automatically reversed to RTL if the language is LTR. For reference, change device language to Arabic and then see AD app as an example.
* [iOS equivalent of Android's `BidiFormatter`](https://stackoverflow.com/questions/37497610/ios-rtl-improperly-displaying-english-inside-rtl-string)