_You can find any item in the project or outside of it by its name. You can search for files, actions, classes, symbols, settings, and UI elements from a single entry point._

1. Press Shift twice to open the search window. By default, PhpStorm displays the list of recent files. Pressing double Shift again or Alt+N for mnemonics will select the Include non-project items checkbox and the list of search results will extend to non-project related items.

![](https://www.jetbrains.com/help/img/idea/2018.3/ps_search_all_window.png)

2. Start typing your query. PhpStorm lists the results dividing them into sections where your query is found.
Press Ctrl+Up or Ctrl+Down (Cmd+Up / Cmd+Down on macOS) to jump between sections.

![](https://www.jetbrains.com/help/img/idea/2018.3/ps_changing_scopes.png)

You can use the following shortcuts to open the search window with the needed scope right from the start:

* Ctrl+N - finds a class by name.

* Ctrl+Shift+N - finds any file or directory by name (supports CamelCase and snake_case).
* If you have a directory or a file that you excluded from your project, PhpStorm will not include it in the search process.

* Ctrl+Shift+Alt+N - finds a symbol.

* Ctrl+Shift+A - finds an action by name. You can find any action even if it doesn't have a mapped shortcut or appear in the menu. For example, Emacs actions, such as kill rings, sticky selection, or hungry backspace.

* To narrow your search, click the Filter icon and select the appropriate option.

For example, when you search for files, you can exclude some file types from your search.

![](https://www.jetbrains.com/help/img/idea/2018.3/ps_exclude_file_type.png)

3. Type / to see the list of settings that you can quickly access. Select the one you need and press Enter

![](https://www.jetbrains.com/help/img/idea/2018.3/ps_search_for_settings.png)

4. You can search for abbreviations. Assign a short code for the action and use the All tab to search for such element and quickly access it. For example, assign an abbreviation for Color Picker.

* In the Settings/Preferences dialog (Ctrl+Alt+S), go to Keymap. From the options on the right select Other | Show Color Picker.

* From the context menu, select Add abbreviation.

![](https://www.jetbrains.com/help/img/idea/2018.3/keymap_color_picker.png)

* In the dialog that opens, specify the abbreviation you are going to use, for example, cp and click OK.

Now, when you type cp in the search field, PhpStorm will display the item to which you've assigned your abbreviation. Press Enter to access the Color Picker dialog.

![](https://www.jetbrains.com/help/img/idea/2018.3/ps_search_everywhere_abbreviation_results.png)