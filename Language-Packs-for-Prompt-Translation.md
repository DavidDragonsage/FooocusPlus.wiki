<img width="1183" height="609" alt="Language Hindi Batch File in batch_startups" src="https://github.com/user-attachments/assets/17178035-dc80-4012-b8b8-63b68c761ae2" />

#  Language Batch Files

FooocusPlus is normally started with a batch file such as this one, **run_FooocusPlus.bat**:

> @echo off<br/>
> python_embedded\python.exe -s FooocusPlusAI\entry_with_update.py --language en  %*<br/>
> pause

In this batch file, "--language en" configures FooocusPlus to use the English language. To select a different language, edit the file or a copy of it, and change the language code - "en" - to one of the other codes in the Language Packs table below.

There are also a few example language batch files in the FooocusPlus/UserDir/batch_startups directory. To use one of these, please copy it to the FooocusPlus directory. In this example, the Hindi startup file has been placed in the FooocusPlus location where it can be used.

<img width="1177" height="514" alt="Language Hindi Batch File in FooocusPlus" src="https://github.com/user-attachments/assets/d94adf37-e1ba-4587-ab09-50e8ceac1a79" />

## Language Pack Codes

The selected language pack will be installed automatically when you start FooocusPlus.

| |Language     | Code | |Language     | Code | |Language     | Code | |
|-|-------------|------|-|-------------|------|-|-------------|------|-|
| | Albanian    |  sq  | | Arabic      |  ar  | | Azerbaijani |  az  | |
| | Basque      |  eu  | | Basque      |  bn  | | Bulgarian   |  bg  | |
| | Catalan     |  ca  | | Chinese (Simplified)|  zh  | | Chinese (Traditional)|  zt  | |
| | Czech       |  cs  | | Danish      |  da  | | Dutch       |  nl  | |
| | English<br/> (UK & US)    |  en  | | Esperanto   |  eo  | | Estonian    |  et  | |
| | Finnish     |  fi  | | French      |  fr  | | Galician    |  gl  | |
| | German      |  de  | | Greek       |  el  | | Hebrew      |  he  | |
| | Hindi       |  hi  | | Hungarian   |  hu  | | Indonesian  |  id  | |
| | Irish       |  ga  | | Italian     |  it  | | Japanese    |  ja  | |
| | Korean      |  ko  | | Kyrgyz      |  ky  | | Latvian     |  lv  | |
| | Lithuanian  |  lt  | | Malay       |  ms  | | Norwegian   |  nb  | |
| | Persian     |  fa  | | Polish      |  pl  | | Portuguese  |  pt  | |
| | Portuguese (Brazil)|  pb  | | Romanian    |  ro  | | Russian     |  ru  | |
| | Slovak      |  sk  | | Slovenian   |  sl  | | Spanish     |  es  | |
| | Swedish     |  sv  | | Tagalog     |  tl  | | Thai        |  th  | |
| | Turkish     |  tr  | | Ukranian    |  uk  | | Urdu        |  ur  | |

## Language Pack Without a Localization File

By itself, a Language Pack supports Prompt Translation, user interface (UI) status messages, UI wildcards and the console window in the selected language. However, without a language localization file - created by a volunteer - the majority of the UI remains in English, as shown below. If you are interested in creating a specific localization file, please see the FooocusPlus Wiki article: [Language Localization File Editing](https://github.com/DavidDragonsage/FooocusPlus/wiki/Language-Localization-File-Editing)

<img width="1011" height="931" alt="Language Hindi Translation - cropped" src="https://github.com/user-attachments/assets/6b443e85-26b6-46e6-bc49-bfb31fe0999e" />