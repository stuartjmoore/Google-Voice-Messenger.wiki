Pure JSON. https://www.google.com/voice/m/x?m=list&l=inbox&o=0&lm=10

A newer feed has been available since the HTML 5 mobile version was released. [http://www.seankovacs.com/2010/01/im-in-love/](http://www.seankovacs.com/2010/01/im-in-love/).

The only way I can find to test the feed is set my user-agent to iPod Touch and use the network inspector.

It's not valid JSON, because the first line is **)]}',**, but the rest is valid.

```JSON
{
    "rnr_xsrf_token": "Ob1JeWD31mnNoPYiEPa3s0v8eTE=",
    "standard_email": "zzz@zzz.com",
    "app_version": 10,
    "secondary_email": "yyy@yyy.com",
    "conversations_response": {
        "status": {
            "status": 0
        },
        "conversation": [
            {
                "id": "17970aa950429c8fd934629bba5d7a0284175ab1",
                "read": false,
                "label": [
                    "inbox",
                    "unread",
                    "sms",
                    "all"
                ],
                "conversation_time": 1355316551431,
                "phone_call": [
                    {
                        "id": "17970aa950429c8fd934629bba5d7a0284175ab1",
                        "message_text": "Congrats... again.",
                        "status": 0,
                        "coarse_type": 6,
                        "did": "+13015552569",
                        "start_time": 1355316551431,
                        "transcript_status": 1,
                        "type": 11,
                        "contact": {
                            "id": 4747002407825637000,
                            "phone_number_formatted": "(240) 555-1038",
                            "phone_number": "+12405551038",
                            "phone_type": 7,
                            "photo_url": "/photos/private/AIbEiAIAAAAjCJ2bqtGfjpGUzQEQhoTBiOSxwYz5ARiG3IWr-N7PoawBMAFgQJsDLZ7zPFao6qfF_mE56lIPlA",
                            "name": "Jon Herrington"
                        }
                    }
                ]
            },
            {
                "id": "cb7499fb4bde9757146d9982eb1438ca84ded8b0",
                "read": true,
                "label": [
                    "starred",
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
                        "did": "+13015552569",
                        "start_time": 1354976833592,
                        "transcript_status": 1,
                        "type": 11,
                        "contact": {
                            "id": 2409942476792026600,
                            "phone_number_formatted": "(240) 643-9119",
                            "phone_number": "+12405559119",
                            "phone_type": 7,
                            "photo_url": "/photos/private/AIbEiAIAAAAjCJ2bqtGfjpGUzQEQ8ou5o-Ci_KSfARj7mMnnt4KYk4YBMAF3uWwZl7aN1w82EcGVHvLium4vpA",
                            "name": "Nicole Soufi"
                        }
                    },
                    {
                        "id": "f0a1f2924b16c09e6f9e7878c44be1287bf1602c",
                        "message_text": "Unrelated: when i told you the winery/vineyards were around exit 40ish on 66 I was WAY off. I'm sure you'll look it up but it's more like exit 18ish ",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354986906226,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 2409942476792026600,
                            "phone_number_formatted": "(240) 555-9119",
                            "phone_number": "+12405559119",
                            "phone_type": 7,
                            "photo_url": "/photos/private/AIbEiAIAAAAjCJ2bqtGfjpGUzQEQ8ou5o-Ci_KSfARj7mMnnt4KYk4YBMAF3uWwZl7aN1w82EcGVHvLium4vpA",
                            "name": "Nicole Soufi"
                        }
                    }
                ]
            },
            {
                "id": "f0eda1c32ef044188eb3e3ef7ede22807e43bc30",
                "read": true,
                "label": [
                    "inbox",
                    "sms",
                    "all"
                ],
                "conversation_time": 1354798302635,
                "phone_call": [
                    {
                        "id": "f0eda1c32ef044188eb3e3ef7ede22807e43bc30",
                        "message_text": " u no.  Will let u no when we no something new.  -L",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354741790071,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "5e356b6b12ddeaebe5cbe828911f9d2840ade402",
                        "message_text": "D.  We're here at the H.  They took his vitals and now waiting to c someone.  His phone is in the car, so just in case u try to call him, I wanted to let",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354741790734,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "807ec1326ff9af8b21ceb6cc293c964421bfc65b",
                        "message_text": "Finally got him into a bed, waiting on blood and urine work-ups.  They just took him away for a scan in radiology.  He's miserable, having chills.",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354748508582,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "46efa31aa7279b5434807f46b98104a75a46db51",
                        "message_text": "Who is this? How are you talking about?",
                        "status": 1,
                        "coarse_type": 6,
                        "did": "+13015552569",
                        "start_time": 1354778635515,
                        "transcript_status": 1,
                        "type": 11,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "7eae2f13436558e2665799b03d5c91e110473be9",
                        "message_text": "king becuz he later gave me a different # (that's why the messages stopped).  Sorry for the disturbance. ",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354798175008,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "fd68583d4cb9246f9d5ff294f7def5e3fece994e",
                        "message_text": "I'm sorry.  My brother was admitted to the hospital yesterday and he gave me a # for his girlfriend.  The doctor-administered morphine must have been tal",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354798175672,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "e5b65e4772ad8fc01ce60021620f786a59dde6ad",
                        "message_text": "No problem; you just had me worried for a while. I'm sorry to hear about your brother.",
                        "status": 1,
                        "coarse_type": 6,
                        "did": "+13015552569",
                        "start_time": 1354798262310,
                        "transcript_status": 1,
                        "type": 11,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    },
                    {
                        "id": "0d240216bbfeea2fd4c0f899e1e011dd28b56181",
                        "message_text": "Thanks - again sorry :-(",
                        "status": 1,
                        "coarse_type": 5,
                        "did": "+13015552569",
                        "start_time": 1354798302635,
                        "transcript_status": 1,
                        "type": 10,
                        "contact": {
                            "id": 0,
                            "phone_number_formatted": "(540) 555-5367",
                            "phone_number": "+15405555367",
                            "name": "+15405555367"
                        }
                    }
                ]
            },
            {
                "id": "ed7727c179a640cde5d73cd668f042750810546f",
                "read": true,
                "label": [
                    "inbox",
                    "voicemail",
                    "all"
                ],
                "conversation_time": 1344981049000,
                "phone_call": [
                    {
                        "id": "ed7727c179a640cde5d73cd668f042750810546f",
                        "transcript": {
                            "confidence": 0.80158424,
                            "word_tokens": [
                                {
                                    "start": 0.95000005,
                                    "word": "Hi",
                                    "confidence": 0.943834,
                                    "end": 1.669
                                },
                                {
                                    "start": 1.669,
                                    "word": "Stu,",
                                    "confidence": 0.8553492,
                                    "end": 1.789
                                },
                                {
                                    "start": 1.8690001,
                                    "word": "i'm",
                                    "confidence": 0.8028259,
                                    "end": 2.069
                                },
                                {
                                    "start": 2.069,
                                    "word": "calling.",
                                    "confidence": 0.7818053,
                                    "end": 2.5600002
                                },
                                {
                                    "start": 2.5600002,
                                    "word": "I'm",
                                    "confidence": 0.47802305,
                                    "end": 2.63
                                },
                                {
                                    "start": 2.63,
                                    "word": "sorry",
                                    "confidence": 0.9058492,
                                    "end": 2.96
                                },
                                {
                                    "start": 2.96,
                                    "word": "to",
                                    "confidence": 0.957138,
                                    "end": 3.13
                                },
                                {
                                    "start": 3.13,
                                    "word": "miss",
                                    "confidence": 0.8791535,
                                    "end": 3.4600003
                                },
                                {
                                    "start": 3.4600003,
                                    "word": "June.",
                                    "confidence": 0.8346518,
                                    "end": 3.7990003
                                },
                                {
                                    "start": 3.7990003,
                                    "word": "Wishing",
                                    "confidence": 0.9656006,
                                    "end": 4.13
                                },
                                {
                                    "start": 4.13,
                                    "word": "you",
                                    "confidence": 0.9648391,
                                    "end": 4.23
                                },
                                {
                                    "start": 4.23,
                                    "word": "All",
                                    "confidence": 0.96132004,
                                    "end": 4.44
                                },
                                {
                                    "start": 4.44,
                                    "word": "the",
                                    "confidence": 0.9589252,
                                    "end": 4.5290003
                                },
                                {
                                    "start": 4.5290003,
                                    "word": "best",
                                    "confidence": 0.9610015,
                                    "end": 4.88
                                },
                                {
                                    "start": 4.88,
                                    "word": "foot.",
                                    "confidence": 0.9506853,
                                    "end": 5.5200005
                                },
                                {
                                    "start": 6.259,
                                    "word": "You",
                                    "confidence": 0.69369906,
                                    "end": 6.3799996
                                },
                                {
                                    "start": 6.3799996,
                                    "word": "have",
                                    "confidence": 0.64434516,
                                    "end": 6.5499997
                                },
                                {
                                    "start": 6.5499997,
                                    "word": "a",
                                    "confidence": 0.62949723,
                                    "end": 6.6099997
                                },
                                {
                                    "start": 6.6099997,
                                    "word": "truck.",
                                    "confidence": 0.6589202,
                                    "end": 6.999
                                },
                                {
                                    "start": 6.999,
                                    "word": "Tomorrow's",
                                    "confidence": 0.8066915,
                                    "end": 7.979
                                },
                                {
                                    "start": 7.979,
                                    "word": "and",
                                    "confidence": 0.66856647,
                                    "end": 8.429001
                                },
                                {
                                    "start": 8.429001,
                                    "word": "look",
                                    "confidence": 0.87370306,
                                    "end": 8.570001
                                },
                                {
                                    "start": 8.570001,
                                    "word": "forward",
                                    "confidence": 0.9602513,
                                    "end": 8.8
                                },
                                {
                                    "start": 8.8,
                                    "word": "to",
                                    "confidence": 0.95357084,
                                    "end": 8.900001
                                },
                                {
                                    "start": 8.900001,
                                    "word": "seeing",
                                    "confidence": 0.9474534,
                                    "end": 9.150001
                                },
                                {
                                    "start": 9.150001,
                                    "word": "you",
                                    "confidence": 0.9668093,
                                    "end": 9.3
                                },
                                {
                                    "start": 9.3,
                                    "word": "soon.",
                                    "confidence": 0.966014,
                                    "end": 9.900001
                                },
                                {
                                    "start": 9.900001,
                                    "word": "Bye.",
                                    "confidence": 0.9602239,
                                    "end": 10.110001
                                },
                                {
                                    "start": 10.179999,
                                    "word": "Matthews",
                                    "confidence": 0.14007284,
                                    "end": 11.08
                                },
                                {
                                    "start": 11.08,
                                    "word": "miss",
                                    "confidence": 0.79246783,
                                    "end": 11.169999
                                },
                                {
                                    "start": 11.169999,
                                    "word": "you.",
                                    "confidence": 0.94584525,
                                    "end": 11.389999
                                },
                                {
                                    "start": 11.389999,
                                    "word": "Bye.",
                                    "confidence": 0.95689404,
                                    "end": 12.049999
                                },
                                {
                                    "start": 13.029,
                                    "word": "If",
                                    "confidence": 0.37404075,
                                    "end": 13.159
                                },
                                {
                                    "start": 13.159,
                                    "word": "You",
                                    "confidence": 0.3722773,
                                    "end": 13.219001
                                },
                                {
                                    "start": 13.219001,
                                    "word": "Could",
                                    "confidence": 0.95660496,
                                    "end": 13.360001
                                },
                                {
                                    "start": 13.360001,
                                    "word": "Be",
                                    "confidence": 0.45162776,
                                    "end": 13.540001
                                },
                                {
                                    "start": 13.540001,
                                    "word": "know.",
                                    "confidence": 0.52966624,
                                    "end": 13.77
                                },
                                {
                                    "start": 13.77,
                                    "word": "Maybe",
                                    "confidence": 0.9659486,
                                    "end": 14.030001
                                },
                                {
                                    "start": 14.219999,
                                    "word": "bye.",
                                    "confidence": 0.89823383,
                                    "end": 14.8
                                }
                            ]
                        },
                        "duration": 17,
                        "status": 1,
                        "coarse_type": 3,
                        "did": "+13015552569",
                        "start_time": 1344981049000,
                        "transcript_status": 1,
                        "type": 2,
                        "contact": {
                            "id": 6930129340968064000,
                            "phone_number_formatted": "+44 5555 842006",
                            "phone_number": "+445555842006",
                            "phone_type": 1,
                            "photo_url": "/photos/private/AIbEiAIAAAAjCJ2bqtGfjpGUzQEQ4pqhyuCI5f2-ARjWgJrI7Y6LwYkBMAFLcTE3dRP0lyMAxSlToEWHr1rIJw",
                            "name": "Parents"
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
        "primary_did": "+13015552569",
        "displayable_valid_amount": [
            "$10.00",
            "$25.00",
            "$50.00"
        ],
        "label": [
            {
                "last_modified_timestamp": 1355656646395,
                "label": "all",
                "unread_count": 1,
                "total_count": 2364
            },
            {
                "last_modified_timestamp": 1355656646395,
                "label": "inbox",
                "unread_count": 1,
                "total_count": 4
            },
            {
                "last_modified_timestamp": 1355656630522,
                "label": "missed",
                "unread_count": 0,
                "total_count": 159
            },
            {
                "last_modified_timestamp": 1355566884557,
                "label": "placed",
                "unread_count": 0,
                "total_count": 453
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
                "last_modified_timestamp": 1355656646395,
                "label": "sms",
                "unread_count": 1,
                "total_count": 1165
            },
            {
                "last_modified_timestamp": 1354786014920,
                "label": "spam",
                "unread_count": 0,
                "total_count": 22
            },
            {
                "last_modified_timestamp": 1355656646395,
                "label": "starred",
                "unread_count": 0,
                "total_count": 1
            },
            {
                "last_modified_timestamp": 1355424216864,
                "label": "trash",
                "unread_count": 0,
                "total_count": 2
            },
            {
                "last_modified_timestamp": 1355656620656,
                "label": "unread",
                "unread_count": 1,
                "total_count": 1
            },
            {
                "last_modified_timestamp": 1355656593180,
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