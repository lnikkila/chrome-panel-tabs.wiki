Version 1.4.0
-------------

- Added: `contextMenus`

  For allowing users to control panels from the context menu.

Version 1.1.0
-------------

- Added: `tabs`

  For accessing the currently active tab and getting a list of open panels for
  the popup.

- Added: `chrome://favicon`

  For displaying the icons in the panel listing.

  Somehow the `faviconUrl` attribute isn’t included in the panel windows’
  tabs, which probably has something to do with panels being experimental.

The improved setup tutorial also required one additional permission:

- Added: `notifications`

  Used only once for guiding the user on the chrome://flags page.

  Notifications have one huge advantage over JavaScript alerts in that case:
  they don’t have to be dismissed before interacting with the page. The user
  can see how to continue the setup straight away.

  In a future version this permission will be replaced with the `infobars`
  permission since that pattern is more suitable. Infobars are not stable as
  of yet.

##### “Why was this `tabs` permission added? It worked fine before.”

Hindsight is 20/20. Version 1.0.0 should have been a beta, since I made it for
my own use and didn’t actually consider the needs of other people when
developing it. It turned out that *other* people [wanted][reddit-1]
[*other*][reddit-2] [things][reddit-3], how about that!

The most requested feature was definitely the ability to turn a panel back
into a tab. I also found myself wanting that feature after using the extension
for a while.

This was where I ran into a problem. Where should I put the button that does
that? The window decorations for the panels seemed like an obvious choice, but
I have no control over them: they’re handled by Chrome. A keyboard shortcut
alone would be too obscure. I didn’t want to mess with content scripts to
inject some sort of a button in the web page; it would be nasty and require
the really scary “read and modify all your data on the websites you visit”
permission.

The only option I had was to add a popup where I could put the UI. But since
I’m now using a popup, I don’t have access to the current tab from it. This is
why the extension needs the `tabs` permission.

Version 1.0.0
-------------

- `storage`

  For saving the setup state. Can also be used for saving user settings in a
  future version.

[reddit-1]: http://www.reddit.com/r/netflix/comments/2ga81v/watch_netflix_while_doing_stuff_picture_in/ckh6zq1
[reddit-2]: http://www.reddit.com/r/netflix/comments/2ga81v/watch_netflix_while_doing_stuff_picture_in/ckhdmln
[reddit-3]: http://www.reddit.com/r/netflix/comments/2ga81v/watch_netflix_while_doing_stuff_picture_in/ckhvnwo