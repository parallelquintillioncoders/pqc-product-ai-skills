# Product Search Technical References

These links are starting points for implementation decisions. Product-search platforms change; verify the live version and behaviour of the chosen engine during implementation. The guidance here is platform-neutral and does not require choosing any one vendor.

## OpenSearch
- Search methods: lexical BM25, vector, and AI search: https://docs.opensearch.org/latest/search-plugins/
- Autocomplete methods: prefix, edge n-gram, search-as-you-type, completion suggester: https://docs.opensearch.org/latest/search-plugins/searching-data/autocomplete/
- Search analyzer configuration: https://docs.opensearch.org/latest/analyzers/search-analyzers/
- Synonym token filter: https://docs.opensearch.org/latest/analyzers/token-filters/synonym/
- Multiword synonym graph: https://docs.opensearch.org/latest/analyzers/token-filters/synonym-graph/
- Bucket aggregations for faceting: https://docs.opensearch.org/latest/aggregations/bucket/
- Pagination options and search_after: https://docs.opensearch.org/latest/search-plugins/searching-data/paginate/
- Point in Time for consistent pagination: https://docs.opensearch.org/latest/search-plugins/point-in-time/
- Search quality optimisation: https://docs.opensearch.org/latest/search-plugins/search-relevance/

## Elasticsearch
- Search suggesters: https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-suggesters
- Ranking evaluation (MRR, precision, discounted cumulative gain): https://www.elastic.co/docs/reference/elasticsearch/rest-apis/search-rank-eval
- Reciprocal Rank Fusion: https://www.elastic.co/docs/reference/elasticsearch/rest-apis/reciprocal-rank-fusion

## Algolia
- Faceting and facet-value search: https://www.algolia.com/doc/guides/managing-results/refine-results/faceting
- Typo tolerance and normalization overview: https://support.algolia.com/hc/en-us/articles/4406975253649-How-does-Algolia-handle-typing-mistakes
- E-commerce search use cases: https://www.algolia.com/use-cases/ecommerce

## Product information for external search engines
- Google Product structured data: https://developers.google.com/search/docs/appearance/structured-data/product
- Google Product variants and ProductGroup: https://developers.google.com/search/docs/appearance/structured-data/product-variants

Important distinction: product-catalog internal search and external SEO/merchant search are related but separate capabilities. Product structured data may improve external search appearance; it does not build or tune the application's internal search engine.
