# Search Maps
Searches the CTM Repository for maps that best match the given query.

### URL Format
**`GET`** `/search/maps?q={query}{&page,per_page,strict}`

### Request Form Data

| Parameter  | Type    | Requirement Type | Description             |
| ---        | ---     | ---              | ---                     |
| `q`        | string  | Required         | The search query string |
| `page`     | integer | Optional         | The page number of results to return<br> [Default: 1] |
| `per_page` | integer | Optional         | A number of results to return per page<br> [Default: 1] [Range: 1-100] |
| `strict`   | boolean | Optional         | When false, search will also return close matches<br> [Default: true] |

### _Example Request_
**`GET`** `http://localhost:8080/search/maps?q=divinity&page=1&per_page=1`

### _Example Response_
```json
{
    "max_page": 1,
    "data": [
        {
            "id": 2,
            "name": "Divinity's End",
            "author": "The DE Team",
            "length": "Long",
            "difficulty": "Medium",
            "description_short": "Divinity's End is a massive collaborative CTM map...",
            "download_count": 21850,
            "type": "Branching",
            "image_url": "/images/div.webp",
            "series": "Pantheon",
            "mc_version": "1.16.5",
            "published": true,
            "upload_date": 0,
            "objective_main": 13,
            "objective_bonus": 16
        }
    ]
}
```

***

# Get Map by ID
This request provides additional map data which is unavailable when querying multiple maps.

### URL Format
**`GET`** `/map/{id}`

### Request Form Data

| Parameter  | Type    | Requirement Type | Description             |
| ---        | ---     | ---              | ---                     |
| `id`       | integer | Required         | The database identifier for the requested map |

### _Example Request_
**`GET`** `http://localhost:8080/maps/1`

### _Example Response_
```json
{
    "id": 1,
    "name": "Moonlight",
    "upload_date": 0,
    "author": "The CTMC",
    "length": "Long",
    "objective_main": 17,
    "objective_bonus": 54,
    "difficulty": "Medium",
    "description_short": "Moonlight is the lovechild of the Rookiewreck mapping event...",
    "download_count": 899,
    "type": "Linear Branching",
    "image_url": "https://ctm-community.github.io/ctm-repository/5886020644119590.webp",
    "series": "Rookiewreck",
    "mc_version": "1.17.1"
}
```