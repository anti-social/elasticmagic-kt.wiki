## Prerequisites

Imagine you are writing a marketplace like Amazon. And you want to have some filters that help users to narrow down their search results.
Something like following:

![image](https://user-images.githubusercontent.com/305899/233420413-c9b65c16-8d41-4ce7-81fb-89376b3d5e38.png)

![image](https://user-images.githubusercontent.com/305899/232853721-88861138-6ef2-4ad7-999f-067eca0884ec.png)

Filters you see above are called _facet_ filters.
 
Using `Elasticsearch` aggregations, it is not a complex task. However, faceted search is not so simple as it looks at first. Firstly you should just make an aggregation for every facet filter. But things get more interesting when a user choose a value from a filter. So you should filter your query according to the selected value, but then your aggregations are also filtered, and thus the selected filter will contain only a single value. To solve the problem, `Elasticsearch` has a special filtering stage called [post_filter](https://www.elastic.co/guide/en/elasticsearch/reference/current/filter-search-results.html#post-filter). But then you should wrap all your facet aggregations into a [filter aggregation](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-bucket-filter-aggregation.html). Except for the selected filter. You can see an example (here and below I will use `yaml`, as it is easier to write by humans and it supports comments by the way):

```yaml
aggs:
  presence:
    terms:
      field: presence
  manufacturer_filter:
    # We should apply all the filters from other facets
    filter:
      term:
        presence: available
    aggs:
      manufacturer:
        terms:
          field: manufacturer
# Post filter will be applied after an aggregation phase
post_filter:
  term:
    presence: available
```

But what if there are thousands of categories and each has dozens of attributes.
Then total number of attributes will be dozens of thousands.

Here I'll describe how we had cooked attribute filters earlier and how we finally managed to optimize them.

## Compress your attributes

Our first solution emerged when we were using `Solr`. In those ancient times `Lucene` had not yet had a feature called _index-time joins_, which is well known as _nested documents_ in `Elasticsearch`.

So we decided to map attributes from a category to limited number of fields. For instance, if we have 2 categories, one of which has 5 attributes and the other has 7 ones, then we only need 7 fields. Of course you need some logic how to map attributes onto fields.

You can utilize a [dynamic templates](https://www.elastic.co/guide/en/elasticsearch/reference/current/dynamic-templates.html) feature to automatically create necessary fields. Thus, your fields might look like: `attr_0`, `attr_1`, `attr_2` and so on.

There is one drawback with this approach. You cannot calculate cross-category facet filters, because any field contains data from different categories.

## Nested documents

[Nested documents](https://www.elastic.co/guide/en/elasticsearch/reference/current/nested.html) was really a great feature when it had appeared.
With nested documents you simply can have 2 fields to store all the attributes:

```yaml
attrs:
  type: nested
  properties:
    attr_id: int
    value_id: int
```

Then you can build a cross-category aggregation:

```yaml
aggs:
  facets:
    # To be able to use nested documents in aggregations
    # we must wrap them into a special `nested` aggregation
    nested:
      path: attrs
    aggs:
      # Make an aggregation to fetch all the attributes
      attrs:
        terms:
          field: attrs.attr_id
        aggs:
          # And for every attribute find its values
          values:
            field: attrs.value_id
```

When there are selected attributes a query becomes quite complex:

```yaml
aggs:
  facets:
    nested:
      path: attrs
    aggs:
      attr_1_filter:
        # Filter nested documents by the selected attribute id
        filter:
          term: {attrs.attr_id: 1}
        aggs:
          # And calculate values for the selected attribute
          attr_1:
            terms:
              field: attrs.value_id
      attrs_filter:
        filter:
          # For non-selected attributes apply all the filters
          bool:
            filter:
            - term: {attrs.attr_id: 1}
            - term: {attrs.value_id: 5}
        aggs:
          attrs:
            # Attributes and their values
            # ...
post_filter:
  # For querying nested fields they also should be wrapped
  nested:
    path: attrs
    query:
      bool:
        filter:
        - term: {attrs.attr_id: 1}
        - term: {attrs.value_id: 5}
```

We had been living with this scheme for several years but then we discovered a better way.

## Homemade nested fields

First of all I should mention that nested fields has bunch of drawbacks:
- nested fields significantly increase number of documents (as every pair of an attribute and its value is indexed as a separate document)
  and an index size
- they heavily impact search performance (your index becomes a sparse one)
- you cannot use some nice features, for example a [sorted index](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-index-sorting.html) is one of them

Sorted index especially useful when you have a lot of queries with a common filter (for instance by category or company). Then you can sort the index by pairs of `category_id` + `id` or `company_id` + `id`. So when there is a corresponding filter in a query, all the documents are placed next to each other in.

But what if we can merge an attribute and its value into a single value. If attributes and their values are 32-bit values, we definitely can pack them into
a single 64-bit value. That's a solution! Just store an attribute id into higher bits and a value id into lower bits. It's really easy:

```java
(((long) attrId) << 32) | (long) valueId
```

Then just add an aggregation for all the attribute values:

```yaml
aggs:
  attrs:
    terms:
      field: attrs
      # Don't forget to set big enough size for the aggregation
      size: 10000
```

Now you only need to unpack each value into an attribute id and a value id and group values by an attribute.

It is not so simple to calculate aggregations for selected attributes so I don't provide a full example. Will just point out that you should utilize either a [scripted metric](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-metrics-scripted-metric-aggregation.html) aggregation or a [runtime fields](https://www.elastic.co/guide/en/elasticsearch/reference/current/runtime-mapping-fields.html) feature if you use `Elasticsearch` from version `7.11`.

We can also pack a float values to use them in range filters:
```java
(((long) attrId) << 32) | (long) Float.floatToIntBits(value)
```

Building range filters is more difficult but we can use the fact that normalized float values are ordered the same way as their integer representations!
Of course we should take into account some facts that there are positive and negative zero floats which are equal. And also negative floats in our case are ordered vice versa. Here you can learn more about floating point numbers: https://floating-point-gui.de/errors/comparison/ .

Using this technique you may filter a search query. In the following example we want to filter items which have attribute id `1` with values from `-1.0` to `1.0` (in `yaml` you can even write hexadecimal numbers and use underscore to improve readability):

```yaml
bool:
  should:
  - range:
      # from +0.0 to 1.0
      # 1.0 is 0x3f800000 if treat it as an integer
      range_attrs: {gte: 0x00000001_00000000, lte: 0x00000001_3f800000}
  - range:
      # from -1.0 to -0.0
      # -0.0 is 0x80000000 and -1.0 is 0xbf800000
      range_attrs: {gte: 0x00000001_80000000, lte: 0x00000001_bf800000}
```

Using this approach we managed to turn on a _sorting index_ feature to group items by categories. It has improved our performance by 20-30%.

## Show me the code

As we use Python and Kotlin as our backend languages we have implemented libraries for both:
- Python: https://github.com/anti-social/elasticmagic-qf-attrs
- a [Kotlin test case](https://github.com/anti-social/elasticmagic-kt/blob/master/integ-tests/src/commonTest/kotlin/dev/evo/elasticmagic/qf/AttrFacetFilterTests.kt#L289) at the moment but a real example is on the way