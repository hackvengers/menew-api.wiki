# API Documentation

## Get OCR bounding box

```
POST /api/menu
```

### Parameters


| Name    | Type                  | Description                                              |
|---------|-----------------------|----------------------------------------------------------|
| `photo` | `multipart/form-data` | **Required**. The menu board image to detect text areas. |

## Get translation text

```
POST /api/menu/text
```

### Parameters

| Name     | Type     | Description                               |
|----------|----------|-------------------------------------------|
| `query`  | `string` | The text to translate.                    |
| `target` | `string` | The language code of the target language. |

## Create a comment

```
POST /api/comment
```

### Parameters

| Name      | Type     | Description                  |
|-----------|----------|------------------------------|
| `content` | `string` | The contents of the comment. |

## List comments

```
POST /api/comment/list
```