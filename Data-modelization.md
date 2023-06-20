# Data modelization

## MCD - MLD
To use on [Mocodo](https://www.mocodo.net/)
```
ARTICLE_HAS_CATEGORY, 1N CATEGORY, 11 ARTICLE
ARTICLE: id, title, content_path, url
NODE_HAS_ARTICLE, 01 NODE, 01 ARTICLE

CATEGORY: id, name
NODE_HAS_CATEGORY, 1N CATEGORY, 11 NODE
NODE: id, title, feedback, date, image
```

## MPD

CATEGORY