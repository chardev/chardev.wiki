The class *UpdateChardevDB* parses Game Files and writes their contents into a chardev database. The parser is implemented in *DBCParser* and is Schema-driven, meaning it relies on the table schema of the currently read DBC file, to determine it's contents. Therefore a working chardev database is necessary.

As it is, the parser updates the whole database. If you need it to update only one table or parse cache files, you've to adapt the *main* method in *UpdateChardevDB*.

If the format of a game file has changed, the parser will throw exceptions. Most time these exceptions say, that the table schema doesn't match the game file, because the column count is incorrect. Comparing a old table with the DBC File (using a Hex Editor) should reveal where a column was added, or which column was removed. That my sound tedious, and it is.

Chardev distinguishes two groups of game files, locale files and static files. Locale files contain localized strings, and therefore have to be parsed for every supported language, whereas static files are only parsed once.

The parser is also able to parse cache files like *Item-sparse.adb* and *Item.adb*, see the *cacheUpdate* methode of *UpdateChardevDB*.