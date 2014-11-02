Supplying Credentials to the JSSPrefs object:
=================
You need a user account with API privileges on your JSS to connect and do anything useful. It is recommended that you create a user specifically for API access, with only the privileges required for the task at hand. For testing purposes, a fully-enabled admin account is fine, but for production, permissions should be finely controlled.

These settings are in the JSS System Settings=>JSS User Accounts & Groups panel.

The preferred method for specifying credentials is to create a preferences file
at "~/Library/Preferences/com.github.sheagcraig.python-jss.plist".  Required
keys include:
- jss_user
- jss_pass
- jss_url (Should be full URL with port, e.g. "https://myjss.domain.org:8443"
and can be set with:
```
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_user <username>
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_pass <password>
defaults write ~/Library/Preferences/com.github.sheagcraig.python-jss.plist jss_url <url>
```

If you want to work with File Share Distribution Points, or a JDS, to upload packages and scripts, see the section below on the DistributionPoints class.

If you are working on a non-OS X machine, the JSSPrefs object falls back to
using plistlib, although it's up to you to create the proper xml file.