Feel free to create issues/PRs for these where they don't already exist.

Also note that a separate list (potentially with overlaps) is being maintained in the Community Forums thread [1.9 dev Errors and strange behaviors](https://community.mybb.com/thread-236516.html).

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

***

From: https://discord.com/channels/215876847634743296/215877079911104522/1020730741866381483

(This applies to 1.8 as well as 1.9).

Adding a key on the `uid` column in the `awaitingactivation` table greatly speeds up queries that otherwise take tens of seconds to run when this table has many entries in it (thousands).

***

(Again, this applies to 1.8 as well as 1.9).

From: https://discord.com/channels/215876847634743296/215877079911104522/1020795385771470908

"It's worth pointing out that when you manage groups > list all users in a group
if you select all users (on the current page) and perform an action... then the admin page goes back to main user list...
not the group you were currently working on...
So I deleted a bunch of accounts from an undesirable group... that worked
except the next time I "selected all users"... well that wasn't users from that group anymore 😦"

***

(As above).

From: https://discord.com/channels/215876847634743296/215877079911104522/1020796179564482661 including excerpts from the short conversation that ensued.

"when you select multiple users and move around the user list... the forum retains in memory everyone you selected
That's a neat feature I guess, but it can be confusing as people usually expect webpages to only interact with stuff currently displayed...

[...]

the forum says "you will do this action on "X" accounts, are you sure you wanna proceed ?

Maybe it could display usernames as a list on that screen, that would pop up more clearly in people's mind maybe ?"

***

(As above).

From: https://discord.com/channels/215876847634743296/215877079911104522/1020805023002804244 and the ensuing discussion in the next few messages.

Descriptions aren't shown for forum categories on the admin/index.php?module=forum-management page.