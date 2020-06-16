# Downloader.ts

There are 3 options how the articles is being scraped (descending by priority). 

#### REST
Common case: WPEN

Example URLs:

Remote: `https://en.wikipedia.org/api/rest_v1/page/mobile-sections/Main_Page`

Local: `http://localhost:6927/edutechwiki.unige.ch/v1/page/mobile-sections/Zim`

Return HTML content: No

Result:
```
{
    "lead": {...},
    "remaining": {
        "sections": [...]
    }
}
```

---

### visualeditor
Example URL:
> https://edutechwiki.unige.ch/fmediawiki/api.php?action=visualeditor&format=json&paction=parse&page=Eonautes

Return HTML content: Yes

Result:
```
{
    "visualeditor": {
        ...
        "content": ""
    }
}
```

---

### local parsoid

Example URL:
> http://localhost:8000/wikem.org/v3/page/pagebundle/COVID-19

Return HTML content: Yes

Result:
```
{
    "contentmodel": "wikitext",
    "html": "",
    ...
}
```
