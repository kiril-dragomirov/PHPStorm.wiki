_When you want to search and replace specific patterns of text, use regular expressions. They can help you in pattern matching, parsing, filtering of results, and so on. Once you learn the regex syntax, you can use it for almost any language._

1. Press Ctrl+R to open the search and replace pane.

2. Select the Regex checkbox to enable the regex syntax. If you need to check the regex syntax reference, click the question mark next to the Regex.

3. Enter a search string in the top field and a replace string in the bottom field.

![](https://www.jetbrains.com/help/img/idea/2018.3/regex_search_and_replace_fields.png)

4. When you search for metacharacters such as .[{()\^$|?*+, you need to escape them with backslash (\) so they can be recognized.

For example, if you need to find ., type \. in the search field.

5. If the Match Case checkbox is cleared, PhpStorm searches for both lower and upper cases. Select the Match Case checkbox to match the case of the specified range.

![](https://www.jetbrains.com/help/img/idea/2018.3/match_case_regex.png)