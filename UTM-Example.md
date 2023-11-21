
### Sample
```
        {
            "source": "query",
            "type": "string",
            "apply": [
                { "tag": "campaign.source", "key": "utm_source"},
                { "tag": "campaign.name", "key": "utm_campaign"},
                { "tag": "campaign.medium", "key": "utm_medium"},
                { "tag": "campaign.term", "key": "utm_term"},

                {"tag": "partner.src", "key": "src"},
                {"tag": "partner.affPath", "key": "aff_sub4"},
                
                {
                    "tag": "segment", "key": "segment",
                    "storage": { "type": "session", "key": "segment","resolveWith": "cached"}
                } 
            ]
        }
    ]
}
```