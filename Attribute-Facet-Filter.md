## Prerequisites

Imagine you are writing a marketplace like Amazon. And you want to have some filters that help users to narrow there search result.
Something like following:

![image](https://user-images.githubusercontent.com/305899/232854705-3018b10c-54c3-425e-8d69-38fe5a1844b6.png)

![image](https://user-images.githubusercontent.com/305899/232853721-88861138-6ef2-4ad7-999f-067eca0884ec.png)

Filters you see above are called _facet_ filters.
 
Using Elasticsearch aggregations it is not a complex task. But what if there are thousands of categories and each has dozens of attributes.
Then total number of attributes will be dozens of thousands.

To be honest faceted search is not so simple as it looks at first. Things become more complex when user chose a value from a filter.
So you should filter your query according to the selected value but then your aggregations is also filtered and thus the
selected filter contains only the selected value. Elasticsearch has a special filtering stage called [post_filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/filter-search-results.html#post-filter). But then you should wrap all your facet aggregations into a [filter aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-filter-aggregation.html). Except for the selected filter.

**TODO**: Provide an example of Elasticsearch query

Here I'll describe how we had cooked attribute filters earlier and how we finally managed to optimize them.

## Compress your attributes

Our first solution emerged when we were using Solr. In those ancient times Lucene had not yet had a feature called _index-time joins_. Which is well known as _nested documents_ in Elasticsearch.

So we decided to map attributes from a category to limited number of fields. For instance, if we have 2 categories one of which has 5 attributes and the other has 7, then we only need 7 fields. Of course you need some logic how to map attributes onto fields.

You can utilize a [dynamic templates](https://www.elastic.co/guide/en/elasticsearch/reference/current/dynamic-templates.html) feature to automatically
created necessary fields. Thus your fields might look like: `attr_0`, `attr_1`, `attr_2` and so on.

There is one drawback with this approach. You cannot calculate cross-category facet filters because of any field contains data from different categories.

## Nested documents

[Nested documents](https://www.elastic.co/guide/en/elasticsearch/reference/current/nested.html) was really a great feature when it had appeared.
With nested documents you simply can have 2 fields for all the attributes:

```yaml
attrs:
  type: nested
  properties:
    attr_id: int
    value_id: int
```

Then you can build a cross-category aggregation:

**TODO**: Aggregation example
```yaml

```

We had been living with this scheme for several years but then we discovered a better way.

## Home-made nested fields

First of all solution with nested fields has bunch of drawbacks:
- nested fields significantly increase number of documents (as every pair of an attribute and a value is indexed as a separate document)
  and an index size
- they heavily impact search performance (your index becomes a sparse one)
- you cannot use some features, for example a [sorting index](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-index-sorting.html) is one of them

But what if we can merge an attribute and a value into a single value. If attributes and their values are 32-bit values we definitely can pack them into
a single 64-bit value. That's a solution! Just shift left an attribute id and use bitwise `OR` merge it with a value id. It's so simple:

```java
(((long) attrId) << 32) | (long) valueId
```

We can also pack a float values to use them in range filters:
```java
(((long) attrId) << 32) | (long) Float.floatToIntBits(value)
```

Building range filters is more difficult but we can use the fact that normalized float values are ordered the same way as their integer representations!
Of cause we should take into account some facts that there are positive and negative zero floats which are equal. And also negative floats in our case are ordered vice versa. Here you can learn more about floating point numbers: https://floating-point-gui.de/errors/comparison/

Using this approach we managed to turn on a sorting index feature which improved our performance by 20-30%.

## Show me the code

As we use Python and Kotlin as our backend languages we have implemented libraries for both:
- Python: https://github.com/anti-social/elasticmagic-qf-attrs
- a [Kotlin test case](https://github.com/anti-social/elasticmagic-kt/blob/master/integ-tests/src/commonTest/kotlin/dev/evo/elasticmagic/qf/AttrFacetFilterTests.kt#L289) at the moment but real example is on the way