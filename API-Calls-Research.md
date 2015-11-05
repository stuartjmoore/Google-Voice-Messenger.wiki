# Research

## Other Libraries/Resources

- [Google Voice Java](http://code.google.com/p/google-voice-java/) -- Useless now, Client Login deprecated. Need a new API that uses OAuth.
- [JSON Feeds](http://www.seankovacs.com/2010/01/im-in-love/)
- [HTTP Requests](http://www.googlevoice.org/pages.php?title=sniffing) -- Dead link, the Wayback Machine can't find it, either.
- [Interfacing to Google Voice](http://www.j2i.net/blogengine/post/2009/08/01/Details-of-Interfacing-to-Google-Voice-Part-0-of-n.aspx)
- [voice.js](https://github.com/amper5and/voice.js) -- Useless now, Client Login deprecated. Need a new API that uses OAuth.
- [VoiceMac](https://github.com/GRMrGecko/VoiceMac)
- GVMax -- Useless now, site shut down.

## Tokens

- r=[?]
- _rnr_se=[?] - Needs to be URL encoded
- GALX=[?]
- gvx=[?]
- page=p2 - Pagination

## URLs

### Get Token

*URL*

/voice/xpc/?xpc=%7B%22cn%22%3A%22i70avDIMsA%22%2C%22tp%22%3Anull%2C%22pru%22%3A%22https%3A%2F%2Fwww.google.com%2Fvoice%2Fxpc%2Frelay%22%2C%22ppu%22%3A%22https%3A%2F%2Fwww.google.com%2Fvoice%2Fxpc%2Fblank%2F%22%2C%22lpu%22%3A%22https%3A%2F%2Fclients4.google.com%2Fvoice%2Fxpc%2Fblank%2F%22%7D

*via*

https://github.com/GRMrGecko/VoiceMac/blob/610dc8126f10b676fda4d573fb1983f9f17c248e/Classes/VoiceBase/MGMInstance.m

***

### Message List

To retrieve a user's messages. Looks to be harder to get (strange cookies), but provides a much better response. Simple JSON with all the needed data.

*URL*

- https://www.google.com/voice/m/x?m=list&l=inbox&o=0&lm=10
- https://www.google.com/voice/m/x?m=list&l=sms&o=0&lm=10

*Response*

JSON

### Message Lists (old & crappy response)

To retrieve a user's messages. Easier to get, but more complex and larger data. Returns unneeded HTML and the JSON doesn't seem to have all the information.

*URL*

- https://www.google.com/voice/inbox/recent/inbox/
- https://www.google.com/voice/inbox/recent/starred/
- https://www.google.com/voice/inbox/recent/sms/
- https://www.google.com/voice/inbox/recent/spam/
- https://www.google.com/voice/inbox/recent/trash/
- https://www.google.com/voice/b/0/inbox/search/?q=[query/name/phonenumber]&v=[unknown]

*Response*

XML of JSON & HMTL

***

### Push Notifications

The URL (and headers) to enable push notifications.

*URL*

https://clients4.google.com/voice/xpc/checkMessages?r=[something]

*Response*

JSON of all unread counts (No HTML!)

***

### Send Message

To send a message.

*URL*

POST /voice/sms/send/ phoneNumber=[number to text]&text=[URL Encoded message]&_rnr_se=[pull from page]

***

### Mark Read, Starred, Archived, Deleted, Spam

*URL*

POST /voice/inbox/mark/ messages=[message id]&read=1&_rnr_se=[pull from page]

***

### Login

The URL and returned tokens to log a user in. Old?

*URL*

POST /accounts/ClientLogin accountType=GOOGLE&Email=[google account]&Passwd=[google password]&service=grandcentral&source=[your app name]

*Also*

- https://code.google.com/p/qgvdial/source/browse/experiments/01-login/mainwindow.cpp
- https://accounts.google.com/ServiceLogin
- https://accounts.google.com/SmsAuth

*Also also*

- http://pastie.org/pastes/993425
- https://www.google.com/accounts/ServiceLogin
- https://www.google.com/accounts/ServiceLoginAuth

***

### Unknown

*URL*

https://www.google.com/voice/new/u/0/experiments

*Response*

JSON of just "[0]"

***

### Unsorted URLs

- https://www.google.com/voice/inbox/recent/starred/
- https://www.google.com/voice/inbox/recent/all/
- https://www.google.com/voice/inbox/recent/spam/
- https://www.google.com/voice/inbox/recent/voicemail/
- https://www.google.com/voice/inbox/recent/sms/
- https://www.google.com/voice/inbox/recent/recorded/
- https://www.google.com/voice/inbox/recent/placed/
- https://www.google.com/voice/inbox/recent/received/
- https://www.google.com/voice/inbox/recent/missed/
- https://www.google.com/voice/settings/editDefaultForwarding/
- https://www.google.com/voice/settings/editGeneralSettings/
- https://www.google.com/voice/settings/tab/phones
- https://www.google.com/voice/settings/tab/groups
- https://www.google.com/voice/settings/tab/voicemailsettings
- https://www.google.com/voice/settings/editGroup/