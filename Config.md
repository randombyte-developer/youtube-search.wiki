There's the `general.conf` and the `texts.conf` in the `config/youtube-search` folder.

### `general.conf`

Excerpt of the config:


```
api-key="<Your API key>"

intercepted-keywords=[
    {
        keywords=[
            torch
        ]
        messages=[
            "Torches can be used to light up a certain area."
        ]
    }
]
# This will be put in front of every query done by users
query-prefix="+minecraft 1.12"
results-count=6
```

*Get your API key at https://console.developers.google.com*. Create a new project and API key, activate the YouTube API for that key.

### `texts.conf`

Set the displayed messages to the user in here. You can also set a limit of how many characters of the video titles are shown.