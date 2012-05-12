## Översättningar för plugin
### PHP
Installera programmet Poedit från [Poedit](http://www.poedit.net/). Gör följande för att skapa en ny översättning:
* Öppna Poedit
* File -> New Catalog...
* Ange i fliken **Project info**: `Palmate-xxx, Palmate, , Swedish, Sweden, UTF-8, UTF-8`
* Ange i fliken **Paths**: Base path = `wordpress/wp-content/plugins/palmate-admin-option`, Paths = `.`
* Ange i fliken **Keywords**: `__`
* Tryck OK

Ange att spara filen till: `langs\palmate-sv_SE.po`

### TinyMCE
Gör på samma sätt som i `palmate-post-calendar`
* Inkludera `tinyMCEPopup.requireLangPack();`
* Lägg språkfiler i en underkatalog `langs\sv.js`
* Hämta översättning via `tinyMCEPopup.editor.getLang('update')`
