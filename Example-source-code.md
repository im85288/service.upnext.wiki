# Sending a JSONRPC signal to the Up Next add-on
The following example code can help implement **Up Next** integration without requiring **Addon Signals**.

Typically to send the message to the **Up Next** add-on, you would do:
```python
from base64 import b64encode
from json import dumps
from kodiutils import notify, to_unicode
data = [to_unicode(b64encode(dumps(next_info).encode()))]
notify(sender='plugin.video.foobar.SIGNAL', message='upnext_data', data=data)
```

#### kodiutils.py
```python
import xbmc

def notify(sender, message, data):
    """Send a notification to Kodi using JSON RPC"""
    result = jsonrpc(method='JSONRPC.NotifyAll', params=dict(
        sender=sender,
        message=message,
        data=data,
    ))
    if result.get('result') != 'OK':
        xbmc.log('Failed to send notification: {error}', error=result.get('error').get('message'), 4)
        return False
    return True

def jsonrpc(*args, **kwargs):
    """Perform JSONRPC calls"""
    from json import dumps, loads

    # We do not accept both args and kwargs
    if args and kwargs:
        xbmc.log('Wrong use of jsonrpc()', 4)
        return None

    # Process a list of actions
    if args:
        for (idx, cmd) in enumerate(args):
            if cmd.get('id') is None:
                cmd.update(id=idx)
            if cmd.get('jsonrpc') is None:
                cmd.update(jsonrpc='2.0')
        return loads(xbmc.executeJSONRPC(dumps(args)))

    # Process a single action
    if kwargs.get('id') is None:
        kwargs.update(id=0)
    if kwargs.get('jsonrpc') is None:
        kwargs.update(jsonrpc='2.0')
    return loads(xbmc.executeJSONRPC(dumps(kwargs)))

def to_unicode(text, encoding='utf-8', errors='strict'):
    """Force text to unicode"""
    if isinstance(text, bytes):
        return text.decode(encoding, errors=errors)
    return text
```