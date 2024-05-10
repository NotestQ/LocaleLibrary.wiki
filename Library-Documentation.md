!!TODO!!

https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-lcid/a9eac961-e77d-41a6-90a5-ce1a8b0cdb9c
Example:
```csharp
private void Awake()
{
    CultureInfo cultureInfo = new CultureInfo("pt-BR"); // Creates a culture info from a given language tag
    Locale locale = LocalizationHandler.GetCreateLocale(cultureInfo);
    LocalizationHandler.AddKeyTranslationForLocale(locale, "VirtualInsanity", "Futuros feitos de insanidade virtual agora"); // Adds translation from a key that acts as an universal identifier for all languages to pt-BR which is our CultureInfo
    string untranslatedString = "Futures made of virtual insanity now";
    string? translatedString = LocalizationHandler.GetLocalizedString("VirtualInsanity"); // Mirror for the library to LocalizationKeys' GetLocalizedString with a string as its parameter
}
```