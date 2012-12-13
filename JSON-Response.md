# **MESSAGE**

XML>JSON+HTML response. https://www.google.com/voice/inbox/recent/inbox/

Using just the JSON is not suitable for us, we would have to regex through the HTML as well. Pure JSON is likely better (see below).

     "197677b028a52c4831c6c9476aa56a72283f6d0a": {

          "id": "197677b028a52c4831c6c9476aa56a72283f6d0a",

          "phoneNumber": "+1##########",

          "displayNumber": "(###) ###-####",

          "startTime": "1355346189554",

          "displayStartDateTime": "12/12/12 2:03 PM",

          "displayStartTime": "2:03 PM",

          "relativeStartTime": "93 minutes ago",

          "note": "",

          "isRead": true,

          "isSpam": false,

          "isTrash": false,

          "star": false,

          "messageText": "@@@@@@@@@@@@@@@@@",

          "labels": ["sms", "all"],

          "type": 11,

          "children": ""

      }

***

Pure JSON. https://www.google.com/voice/m/x?m=list&l=inbox&o=0&lm=10

A newer feed has been available since the HTML 5 mobile version was released. [http://www.seankovacs.com/2010/01/im-in-love/](http://www.seankovacs.com/2010/01/im-in-love/).

The only way I can find to test the feed is set my user-agent to iPod Touch and use the network inspector.

It's not valid JSON, because the first line is **)]}',**, but the rest is valid.

```JSON
{
    "rnr_xsrf_token": "Ob1JeWD31mnNoPYiEPa3s0v8eTE=",
    "standard_email": "######@gmail.com",
    "app_version": 10,
    "secondary_email": "######@######.com",
    "conversations_response": {
        "status": {
            "status": 0
        },
        "conversation": [
            {
                "id": "cb7499fb4bde9757146d9982eb1438ca84ded8b0",
                "read": true,
                "label": [
                    "inbox",
                    "sms",
                    "all"
                ],
                "conversation_time": 1354986906226,
                "phone_call": [
                    {
                        "id": "cb7499fb4bde9757146d9982eb1438ca84ded8b0",
                        "message_text": "I like the new evil Dexter.",
                        "status": 1,
                        "coarse_type": 6,
                        "did": "+1##########",
                        "start_time": 1354976833592,
                        "transcript_status": 1,
                        "type": 11,
                        "contact": {
                            "id": 2409942476792026600,
                            "phone_number_formatted": "(###) ###-####",
                            "phone_number": "+1##########",
                            "phone_type": 7,
                            "photo_url": "/photos/private/####",
                            "name": "Nicole ####"
                        }
                    },
                    {
                        "id": "f0a1f2924b16c09e6f9e7878c44be1287bf1602c",
                        "message_text": "Unrelated: when i told you the winery/vineyards were around exit 40ish on 66 I was WAY off. I'm sure you'll look it up but it's more like exit 18ish ",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+1##########",
                        "start_time": 1354986906226,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 2409942476792026600,
                            "phone_number_formatted": "(###) ###-####",
                            "phone_number": "+1##########",
                            "phone_type": 7,
                            "photo_url": "/photos/private/####",
                            "name": "Nicole ####"
                        }
                    }
                ]
            }
        ]
    },
    "account_status": {
        "max_balance": 700000,
        "displayable_max_balance": "$70.00",
        "paid_credit": 100000,
        "status": {
            "status": 0
        },
        "primary_did": "+1##########",
        "displayable_valid_amount": [
            "$10.00",
            "$25.00",
            "$50.00"
        ],
        "label": [
            {
                "last_modified_timestamp": 1355378012989,
                "label": "all",
                "unread_count": 0,
                "total_count": 2361
            },
            {
                "last_modified_timestamp": 1355378012989,
                "label": "inbox",
                "unread_count": 0,
                "total_count": 1
            },
            {
                "last_modified_timestamp": 1351781238057,
                "label": "missed",
                "unread_count": 0,
                "total_count": 159
            },
            {
                "last_modified_timestamp": 1352833862770,
                "label": "placed",
                "unread_count": 0,
                "total_count": 450
            },
            {
                "last_modified_timestamp": 1345050855620,
                "label": "received",
                "unread_count": 0,
                "total_count": 521
            },
            {
                "last_modified_timestamp": 1303063638426,
                "label": "recorded",
                "unread_count": 0,
                "total_count": 1
            },
            {
                "last_modified_timestamp": 1355378012989,
                "label": "sms",
                "unread_count": 0,
                "total_count": 1165
            },
            {
                "last_modified_timestamp": 1354786014920,
                "label": "spam",
                "unread_count": 0,
                "total_count": 22
            },
            {
                "last_modified_timestamp": 1343603824258,
                "label": "starred",
                "unread_count": 0,
                "total_count": 0
            },
            {
                "last_modified_timestamp": 1355215846149,
                "label": "trash",
                "unread_count": 0,
                "total_count": 1
            },
            {
                "last_modified_timestamp": 1355215826472,
                "label": "unread",
                "unread_count": 0,
                "total_count": 0
            },
            {
                "last_modified_timestamp": 1345130493268,
                "label": "voicemail",
                "unread_count": 0,
                "total_count": 65
            }
        ],
        "displayable_account_balance": "$4.86",
        "active_in_use": true,
        "type": 2,
        "valid_amount": [
            100000,
            250000,
            500000
        ],
        "account_balance": 48600
    }
}
```