# Content
Translations for the Wikimedia Foundation website are provided by a community-translator based initiative operated by the Foundation's Movement Communications team. Languages are added to the website as the project's capacity and number of supported languages continues to grow. Please [contact the organization websites team](Contacting-the-team) with any related inquiries.

# Technical

Translation support for the Wikimedia Foundation website is done using the [MultilingualPress WordPress plugin](https://multilingualpress.org/), which this theme is designed to support.

MultilingualPress handles editorial content (posts and pages). It does not translate the theme's own interface strings — labels such as "Amount", "Donate now", or menu text baked into the templates. Those use gettext, described below.

# Developer: theme UI strings

The theme's own interface strings are translated with gettext. Source strings live in the PHP and JavaScript, and translations live in per-language catalogues under `languages/`.

To add or update a translation:

1. Wrap the string in a gettext call with the `shiro` text domain, for example `esc_html_e( 'Amount', 'shiro' )` or `__( 'Amount', 'shiro' )`.
2. The string is extracted into the template catalogue `languages/shiro.pot`. Each language has a `.po` file — `languages/fr_FR.po`, `languages/he-IL.po`, and so on.
3. Fill the `msgstr` for your string in each language's `.po` file. Keep the file UTF-8, and escape `"` and `\` inside the translation.
4. Recompile the binary catalogue that WordPress loads at runtime:

   ```
   msgfmt languages/<locale>.po -o languages/<locale>.mo
   ```

   Do this for every `.po` file you changed. Never hand-edit a `.mo` file — it is generated from the `.po`.

The theme renders these strings in PHP, so it loads them from the `.mo` files. It ships no JavaScript string catalogues (`.json`), so there is no `make-json` step. If you add translated strings to the theme's JavaScript, that changes — generate the `.json` files with `wp i18n make-json languages --no-purge` and document it here.

`wp i18n make-mo` is the equivalent of the `msgfmt` command above and works too, if you have WP-CLI and the local environment running. `msgfmt` (from GNU gettext) needs neither.