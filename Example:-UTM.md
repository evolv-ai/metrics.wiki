
### Key Concepts
- [Source: query](https://github.com/evolv-ai/metrics/wiki/Source:-query)
- [Attribute: apply](https://github.com/evolv-ai/metrics/wiki/Attribute:-apply)

### Example
```
        {
            "source": "query",
            "type": "string",
            "apply": [
                { "tag": "campaign.source", "key": "utm_source"},
                { "tag": "campaign.name", "key": "utm_campaign"},
                { "tag": "campaign.medium", "key": "utm_medium"},
                { "tag": "campaign.term", "key": "utm_term"},
                { "tag": "campaign.content", "key": "utm_content"}
            ]
        }
    ]
}
```