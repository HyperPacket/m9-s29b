# Learner Notes — Stretch Thu (GraphRAG hybrid retrieval)

Use this file to capture your design decisions and what you observed.
It is read by the TA during grading.

## Design decisions

### Vector candidates
- How did you call the Neo4j vector index? Any parameters you tuned?
I called the Neo4j vector index using the `db.index.vector.queryNodes` procedure with parameterized Cypher `$k` and `$vector`. I used the same $k$ value provided to the function (k=10).

- Did you experiment with a candidate-k different from the returned-k?
No, I kept it simple and used the same `k` for both the candidate retrieval from Neo4j and the final fused list size, as requested.

### Traversal
- Did you fetch context lazily (per candidate) or in a single batched query? Why?
I fetched the context lazily (per candidate) using a single query per recipe ID inside a loop. Given the small dataset (50 recipes) and small `k` (<= 10), this approach is straightforward and sufficiently performant without the complexity of batching.

### Fusion
- You implemented the documented fusion rule. Briefly: where do you think this rule under-performs? Sketch one alternative fusion rule (e.g., weighted by ingredient overlap, or by hierarchical cuisine match) and a quick hypothesis about which queries it would help most.
The documented rule gives a flat 0.1 boost if any ingredients exist, treating a recipe with 1 matching ingredient the same as one with 10. It under-performs on queries that mention specific ingredients. An alternative fusion rule would be to calculate the overlap count between the query's extracted ingredients and the recipe's ingredients. This would help most on queries heavily focused on specific ingredient combinations.

## Eval observations

- Which of the 8 eval queries did your pipeline retrieve well?
It retrieved most queries perfectly (Recall@10 = 1.00), such as 'stir-fried spicy chicken with peppercorn', 'classic italian pizza with basil and mozzarella', and 'warm bowl of japanese noodles with broth and pork'.

- Which ones surfaced fewer gold ids, and what does the failure look like? (Wrong cuisine? Lexically similar but topically distant?)
The query 'healthy green salad with vinaigrette' surfaced 0 gold ids. The failure mode suggests it brings up items that are lexically similar to words like "healthy" or "green" but topically distant from the specific salad recipe, or the recipe description lacks these exact lexical terms.

- What does this suggest about the limits of MiniLM-L6-v2 as the embedding choice on a recipe-domain corpus?
It highlights that MiniLM-L6-v2, being a general-purpose sentence embedder, struggles with domain-specific semantic mappings (e.g., specific salad ingredients vs. the concept of a "green salad with vinaigrette") when lexical overlap is low, as it was not fine-tuned on culinary data.

## Production framing

GraphRAG hybrid retrieval — vector index + graph traversal fused at
answer time — is a first-class production pattern; it is the same
*schema-bounded NL→evidence* primitive you saw on Weaviate in Module 8
and will see again on the deployment surface in Module 10. The engine
differs (Weaviate's HNSW versus Neo4j's native vector index); the
primitive does not. Note one place where the Neo4j-side fusion gave
you a result that a vector-only Weaviate pipeline could not have
produced.
