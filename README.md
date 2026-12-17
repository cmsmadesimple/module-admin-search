# AdminSearch

Find a literal string in CMS Made Simple pages, templates and other database records. Use AdminSearch to locate references before renaming a CSS class, replacing a Smarty tag or removing an HTML element.

## Find references

1. Open AdminSearch in the admin panel.
2. Enter a distinctive fragment such as `class="hero"` or `{Navigator`. AdminSearch treats the whole input as one string, including spaces.
3. Choose the sections to search. Your editing permissions determine which sections are available.
4. Expand each group of matches. Follow the edit link, when available, to inspect the item in context.

For a class that might appear alongside other classes, search for just the class name. Searching for `class="hero"` would miss `class="hero wide"`.

## Search scope

AdminSearch is an editing tool. Use the Search module to provide a search form for site visitors.
