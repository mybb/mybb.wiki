Feel free to create issues/PRs for these where they don't already exist.

***

Do we still need the `alt_trow()` function in `inc/functions.php` given that we have an alternative in `inc/src/Twig/Extensions/ThemeExtension.php`?

***

Do we even need the one in `ThemeExtension.php`? It's used only once, in `inc/views/base/newreply/newreply.twig`.

***

From: https://discord.com/channels/215876847634743296/215876989733568512/990214923911069757

In `mycode_parse_img()` in `inc/class_parser.php`, all instances of $alt should be converted to $image['alt'].

PR #4548.

***

From: https://discord.com/channels/215876847634743296/215876989733568512/990982518662660106

In `admin/modules/config/smilies.php`: initialise `$errors` and check with `is_dir()` (and probably `is_readable()` too) before calling `opendir()`.

***

From: https://discord.com/channels/215876847634743296/378987603325747201/992347502827290635

"Url.twig template needs to set name|raw because nesting url img tag together will output img html as text
Not just url.twig, any .twig parser template must use |raw for output because stacking other tags will render just html as text"

***

From: https://discord.com/channels/215876847634743296/378987603325747201/992643656181883032

"There is parse validation error for img tag if you add new line [img]img.png

[/img]

The problem is alt, it must contain str replace for \n and \r"

***

From: https://discord.com/channels/215876847634743296/378987603325747201/992673267884240906

"[quote]text[/quote] is hard coded instead of using templates like [quote=username]text[/quote], no idea why. If we can customize the quote with username we should be able to customize the one without it...
Line 857"