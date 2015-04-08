This page is a place to document the structure of specific Elasticsearch queries we'll need. $VARIABLE indicates something that needs to be inserted programmatically.

### Random set of fingerprint values
Returns only values of fingerprint in response.
```
{
    "fields": ["dish_name_fingerprint"],
    "query": {
        "function_score": {
            "query": {
                "match_all": {}
            },
            "functions": [
                {"random_score": {
                    "seed": $SEED_VALUE
                        }
                    }
                ]
            }
        }
}
```

### Matches Fingerprint Faceted by Dish Id
Returns no document body &mdash; everything of interest is in aggregations

```
{
    "size": 0,
    "query": {
            "filtered": {
                "query": {
                    "match_all": {}
                },
                "filter": {
                    "term": {
                        "dish_name_fingerprint": $FINGERPRINT_VALUE
                    }
                }
            }
        },
    "aggregations": {
        "dish": {
            "terms": {
                "field": "dish_id",
                "size": 0
            },
            "aggregations": {
                "top_names": {
                    "top_hits": {
                        "size": 1,
                        "_source": {
                            "include": [
                                "dish_name",
                                "dish_menus_appeared"
                            ]
                        },
                        "sort": [
                            {
                                "dish_menus_appeared": {
                                    "order": "desc"
                                }
                            }
                        ]
                    }
                }
            }
        }
    }
}
```

### Aggregated Dishes for Fingerprint
```
{
    "size": 0,
    "query": {
        "filtered": {
            "filter": {"term": {"dish_name_fingerprint": $FINGERPRINT_VALUE}}
        }
    },
    "aggs": {
        "dishes": {
            "terms": {
                "field": "dish_id",
                "size": 0
            }
        }
    }
}
```

### Mapping for Term Index
```
{
    "term": {
        "dynamic": "strict",
        "date_detection": "true",
        "_id": {
            "path": "term_id"
        },
        "properties": {
            "date_created": {
                "type": "date",
                "format": "date_optional_time"
            },
            "responsible": {
                "type": "string",
                "index": "not_analyzed"
            },
            "fingerprint_value": {
                "type": "string",
                "index": "not_analyzed"
            },
            "index_term": {
                "type": "string",
                "index": "not_analyzed"
            },
            "term_id": {
                "type": "string",
                "index": "not_analyzed"
            },
            "dishes_aggregated": {
                "type": "string",
                "index_name": "dish_id"
            }
        }
    }
}
```