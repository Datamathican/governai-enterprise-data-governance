# GovernAI interview guide

Describe this as an AI-assisted, offline retrieval baseline, not a deployed LLM product. Reproduce the tests and inspect the code before claiming ownership of any implementation.

1. **What problem does it solve?** Consistent glossary lookup and reviewable data quality rule drafting.
2. **What is a KDE?** A key data element whose quality matters to business or control outcomes; classification depends on organisational policy.
3. **What is RAG?** Retrieve evidence and condition generation on it. This prototype implements retrieval and extractive drafting, not neural generation.
4. **Why TF-IDF?** Cheap, deterministic, interpretable lexical baseline; synonyms may be missed.
5. **How does cosine similarity work?** Normalised dot product of query and document vectors.
6. **Why use bigrams?** Preserve some local phrase context, such as customer identifier.
7. **What is recall@3?** Fraction of queries with a relevant source among the first three results.
8. **What does 100% accuracy mean here?** Eight authored examples passed; it is not a generalisation estimate.
9. **How do you handle unknown queries?** Abstain when no evidence exceeds a fixed similarity threshold.
10. **How are citations grounded?** Answers copy the selected catalogue definition and return its source ID.
11. **How do you detect duplicate terms?** Rank lexical similarity candidates; a steward must decide equivalence.
12. **How is SQL generated safely?** Fixed templates and known fields, not arbitrary model-produced SQL.
13. **Why human approval?** A technically valid rule may misrepresent business policy.
14. **How is tampering detected?** Compare submitted rule with canonical reconstruction before approval and execution.
15. **Is reviewer identity authenticated?** No. Production needs RBAC and immutable audit logs.
16. **What is prompt injection?** Untrusted text attempting to override intended instructions; regex alone is insufficient.
17. **How would you add an LLM?** Structured output adapter, retrieved evidence, citation checks and separate approval boundary.
18. **How would you evaluate it?** Independent labelled retrieval and groundedness benchmark, adversarial and abstention cases.
19. **How would you scale?** Versioned catalogue, hybrid retrieval, metadata filters, access-aware indexing and monitoring.
20. **What are the limitations?** Six fictional entries, tiny benchmark, lexical matching, SQLite-only rules, no neural generation or production security.

## Practical exercises
Add a new catalogue entry and test its retrieval; construct ambiguous queries; compare duplicate thresholds; test each SQL template with nulls and boundary values; design an authenticated approval workflow.
