# ElasticSearch Cheat Sheet

## Basic Operations

### Create an index and a type by elasticsearch.py:

```
from elasticsearch import Elasticsearch
es = Elasticsearch(
	[
		'http://user:pass@host:9200/',
	],
	verify_certs=True
)

# create index
es.indices.create(index="index_name")

# create type
body = {
	'type_name':{
		'properties':{
			'id':{
				'type':'string'
			}
		}
	}
}
es.indices.put_mapping(index="index_name", doc_type="type_name", body=body)
```

### Create a new field not_analyzed:

**background:**

0. the fields in the elasticsearch is default "analyzed";
1. the type "news" need to be "terms-filtered" by the "symbol" field, which is "analyzed";
2. "analyzed" field cannot be "terms-filtered" while "not_analyzed" ones can;
3. "analyzed" field cannot be set to "not_analyzed";

**solution:**

create a new field but "not_analyzed".

```
PUT /datayes/_mapping/news
{
  "properties" : {
    "symbol_list" : {
      "type" :    "string",
      "index":    "not_analyzed"
    }
  }
}
```

### Terms Filter

**background:**

1. "symbol_list" is an array not_analyzed which contains a list of symbols.
2. the user need to fetch the news whose "symbol_list" field contains symbols "000748" and "300140".

**solution:**

```
GET /datayes/news/_search
{
  "query": {
    "filtered": {
      "filter":{
        "terms":{
          "symbol_list": ["000748", "300140"],
          "execution" : "and"
        }
      }
    }
  }
}
```

### Aggregations with Filters

**background:**

The data user need to know the news count of each symbol (equity) after Jan 1st, 2013.

**solution:**

```
GET datayes/news/_search
{
  "query": {
    "filtered": {
      "filter":{
        "bool":{
          "must":[
            {
              "numeric_range": {
                "newsPublishTimestamp": {
                  "gte": "2013-01-01"
                }
              }
            }
          ]
        }
      }
    }
  },
  "aggs" : {
    "symbol_list" : {
        "terms" : { 
          "field" : "symbol_list" ,
          "size": 0
        }
    }
  }
}
```

### Sort

**background:**

The data user need to sort news by published date

**solution:**

```
GET datayes/news/_search
{
  "sort" : [
    { "newsPublishTimestamp" : {"order" : "desc"}},
    "_score"
  ],
    "fields": ["newsPublishSite", "newsInsertTime", "newsPublishTime"],
  "query": {
    "filtered": {
      "filter":{
        "numeric_range": {
          "newsPublishTimestamp": {
            "gte": "2015-05-13",
            "lt": "2015-05-14"
          }
        }
      }
    }
  }
}
```