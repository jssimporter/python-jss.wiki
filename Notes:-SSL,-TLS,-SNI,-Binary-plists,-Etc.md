Advanced Arguments for the JSS object:
=================
The complete list of arguments for the jss can always be seen by ```dir(jss.JSS)``` in the interpreter.

The "extra" arguments are:
- `ssl_verify`: Bool indicating whether to verify SSL traffic. See below.
- `verbose`: Bool. At the moment doesn't do much more than add in HTML responses to actual API calls.
- `jss_migrated`: Bool. Indicates whether the JSS has been "migrated". This primarily effects whether scripts are copied like files, or posted to the JSS' database. For this to work, `jss_migrated=True` must be set, and you must have a configured SMB/AFP DP(s). See the [Configuration](https://github.com/sheagcraig/python-jss/wiki/Configuration) section for more info.
- `suppress_warnings`: Bool. Defaults to `True`. Disables urllib3 warnings. Enable if you would like to see!

SSL/TLS Errors:
=================
SSL is a mess in python 2.

If you are having issues with your SSL or TLS setup, there are a few things you may want to experiment with.

First, Jamf is now disabling SSL entirely in versions of Casper greater than 9.61 in favor of TLS.

If you'd prefer to stop checking certificates, use the ```JSS()``` parameter ```ssl_verify```, set to ```False```, to disable.

If you are using a certificate that causes a lot of warnings to pop up every time you do a request, there's a ```suppress_warnings``` parameter to ```JSS``` that disables urllib3's warnings. Obviously, this is a dangerous thing to do.

SNI:
=================
Requests is in the process of integrating changes to urllib3 to support Server
Name Indication ('SNI') for python 2.x versions. If you are requesting SSL
verification (which is on by default in python-jss), _and_ your JSS uses SNI,
you will probably get Tracebacks that look like this:

```
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "requests/api.py", line 55, in get
    return request('get', url, **kwargs)
  File "requests/api.py", line 44, in request
    return session.request(method=method, url=url, **kwargs)
  File "requests/sessions.py", line 461, in request
    resp = self.send(prep, **send_kwargs)
  File "requests/sessions.py", line 567, in send
    r = adapter.send(request, **kwargs)
  File "requests/adapters.py", line 399, in send
    raise SSLError(e, request=request)
requests.exceptions.SSLError: hostname 'testssl-expire.disig.sk' doesn't match 'testssl-valid.disig.sk'
```

Installing and/or upgrading the following packages should solve the problem:
- pyOpenSSL
- ndg-httpsclient
- pyasn1

Supposedly, requests with py3.x does not have this problem, so developing with that environment may be a possibility for you as well.

Hopefully this is temporary, although requests' changelog does claim to have "Fix(ed) previously broken SNI support." at version 2.1.0 (Current included version is 2.4.0).

FoundationPlist, binary plists, and Python:
=================
python-jss should handle all plist operations correctly. However, you may see a
warning about FoundationPlist not importing.

OS X converts plists to binary these days, which will make the standard library
plistlib fail, claiming that the plist is "badly formed." Thus, python-jss
includes FoundationPlist. However, if you have installed python from a
non-Apple source (i.e. python.org), FoundationPlist's dependencies will not be
met, and python-jss will fall back to using plistlib. This will also happen on
non-OS X machines, where it should not be a problem, since they shouldn't be
secertly converting preferences to binary when you aren't looking.

To include binary plist support, you will need to ensure that
python-jss/FoundationPlist have access to the PyObjC package, and specifically
the Foundation module. In some circumstances, it can be as easy as adding the
path to the Apple-installed PyObjC to your PYTHONPATH. On my machine:

```
export PYTHONPATH=$PYTHONPATH:/System/Library/Frameworks/Python.framework/Versions/Current/Extras/lib/python/PyObjC:/System/Library/Frameworks/Python.framework/Versions/Current/Extras/lib/python
```

This won't work for Python3.x, and may not work for some setups of 2.x. You
should either try to install PyObjC ```sudo pip install pyobjc```, create a
plist file by hand rather than by using ```defaults``` (you could create the
file as described above and then ```plutil -convert xml1 plist_filename``` , or
just use the username and password arguments to the JSS constructor and avoid
using the JSSPrefs object.