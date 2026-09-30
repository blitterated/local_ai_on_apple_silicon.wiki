# macOS Screen Sharing

* [How to share your Mac’s screen with another Mac remotely](https://www.igeeksblog.com/share-mac-screen-with-another-mac/)

## Remote Machine Set Up

1. __System Settings__ -> __General__
1. Toggle __File Sharing__ _on_.
1. Toggle __Screen Sharing__ _on_.
1. Toggle __Remote Management__ _off_.
1. Click the ⓘ Info Button next to the __Screen Sharing__ toggle switch.
1. Toggle "Anyone may request permission to control screen" off.
1. Toggle "VNC viewrs may control screen with password" on.
1. Add a password.
1. Set "Allow access for" to "Only these users".
1. Add a user account.


## Get Remote Machine's IP Address

### Thunderbolt Network IP Address

1. __System Settings__ -> __Network__
1. Click on __Thunderbolt Bridge__.
1. Note the IP Address displayed.


## Viewing Machine Set Up

1. Open the __Screen Sharing__ app.
1. Click the Plus Button in the top right corner.
1. Enter the remote machine's IP Address found above.
1. Click the __Connect__ button.
1. Select "As Registered User".
1. Enter the user name and password set above on the remote.
1. Click the __Sign In__ button.
1. Select "High Performance".
1. Set __Display Type__ to "1 Virtual Display".
1. Click the __Continue__ button.


## Changing Deskop Spaces on Remote

In the __Screen Sharing__ app on the viewing machine:

1. __View__ -> __Mission Control__ will open Mission Control on the remote machine.
1. Use the mouse/trackpad to select the desktop space you want.

The alternative is to map the remote's __Mission Control__ to a different shortcut key than the viewing machine. No thanks.

