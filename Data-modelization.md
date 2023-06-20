# Data modelization

## MCD - MLD
To use on [Mocodo](https://www.mocodo.net/)
```
ARTICLE_HAS_CATEGORY, 1N CATEGORY, 11 ARTICLE
ARTICLE: id, title, content_path, slug, is_published, publishing_date
NODE_HAS_ARTICLE, 01 NODE, 01 ARTICLE

CATEGORY: id, name
NODE_HAS_CATEGORY, 1N CATEGORY, 11 NODE
NODE: id, title, feedback, date, image
```

## MPD

|article|   |
|---|---|
|id|string|
|title|string|
|content_path|string|
|slug|string|
|is_published|boolean|
|publishing_date|timestamptz|
|category_id|string|
|created_at|timestamptz|
|updated_at|timestamptz|

|node|   |
|---|---|
|id|string|
|title|string|
|feedback|string|
|category_id|string|
|article_id|string or null|
|created_at|timestamptz|
|updated_at|timestamptz|

|category|   |
|---|---|
|id|string|
|name|string|
|created_at|timestamptz|
|updated_at|timestamptz|