#Search Endpoint

The Movie DB provides a powerful endpoint for searching the whole database by using APP api_key. 

### Pre-Requirements

A valid api key should be provided as a query string to be able to request data from the endpoint. How to create an api key is described in [this wiki page](https://github.com/ardaogulcan/SWE573/wiki/The-MovieDB-API).

## ***GET*** /search/movie

API end point for searching movies.

### Query Parameters
| Key | Type | Description | Required |
|---|---|---|---|
| api_key | string | api_key generated for app | yes |
| query | string | search term | yes |
| language | string | ISO 639-1 lang key | no |
| include_adult | boolean | include adult content or not | no |
| region | string | search region spesific content ISO 3166-1 region code | no |
| year | integer | search according to year | no |
| primary_release_year | integer | search according to primary release year | no |

### Example Request

```
https://api.themoviedb.org/3/search/movie?api_key=<<api_key>>&language=en-US&query=lord%20of%20the%20rings&page=1&include_adult=false
```

### Example Response

```Javascript
{
    "page": 1,
    "results": [
        {
            "poster_path": "/bxVxZb5O9OxCO0oRUNdCnpy9NST.jpg",
            "adult": false,
            "overview": "Young hobbit Frodo Baggins, after inheriting a mysterious ring from his uncle Bilbo, must leave his home in order to keep it from falling into the hands of its evil creator. Along the way, a fellowship is formed to protect the ringbearer and make sure that the ring arrives at its final destination: Mt. Doom, the only place where it can be destroyed.",
            "release_date": "2001-12-18",
            "genre_ids": [
                12,
                14,
                28
            ],
            "id": 120,
            "original_title": "The Lord of the Rings: The Fellowship of the Ring",
            "original_language": "en",
            "title": "The Lord of the Rings: The Fellowship of the Ring",
            "backdrop_path": "/pIUvQ9Ed35wlWhY2oU6OmwEsmzG.jpg",
            "popularity": 12.375002,
            "vote_count": 6303,
            "video": false,
            "vote_average": 7.9
        }
    ]
    "total_results": 1,
    "total_pages": 1
}
```
