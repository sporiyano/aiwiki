# Understanding embeddings and vector similarity

An employee searches a service manual for a problem described as fluid escaping around a fitting. The manual calls the problem a seal leak. A search system using embeddings may connect the different wording by comparing numerical representations of the query and document passages. This article explains what those representations contain, how similarity is calculated and how to examine a result that looks related but does not answer the question.

## From text to vectors

An embedding is a numerical representation of an input. A text embedding model maps a passage into a list of numbers called a vector. The vector's dimensions are learned features of the model. Individual dimensions generally do not correspond to simple named properties that a reader can interpret directly.

Google's machine learning course describes embeddings as dense representations that can capture relationships between inputs. The useful relationships depend on the model and the data used to train it. A vector is not a stored sentence or a proof that two passages mean the same thing.

Consider a catalog with several descriptions of pumps and filters. A model may place descriptions of similar equipment near one another in its vector space. It can still confuse a question about a particular pump with a passage about a different pump. Exact identifiers and operating conditions require separate checks.

The embedding model has a defined input format and limits. Check the provider's documentation for the selected model. Long documents may need to be divided into passages. Record the passage boundaries and source version so a search result can be traced to the original material.

## Understand similarity

A similarity function compares vectors. Cosine similarity compares their directions using the dot product divided by the product of their lengths. For nonzero vectors, the result ranges from minus one to one in ordinary real-valued arithmetic. The interpretation of a score depends on the representation and the task.

For a simple two-dimensional example, consider vectors (1, 0) and (2, 0). They point in the same direction, so their cosine similarity is one. The vector (0, 1) is perpendicular to the first, giving a cosine similarity of zero. Real text embeddings often have many more dimensions.

The dot product sums the products of corresponding components. For (1, 0) and (2, 0), the dot product is two and the lengths are one and two. Dividing two by two gives one. A zero-length vector cannot be used in the ordinary cosine formula, so the application needs a documented handling rule.

Other search systems use distance or dot-product measures. Their scores can have different scales and directions. Ask the system owner which function the index uses. Do not compare raw scores across unrelated models or search services without establishing their meaning.

A score is not automatically a probability of relevance. A result with a high score can be the nearest available passage even when the collection contains no answer. The application needs a way to handle insufficient evidence.

## Build a searchable collection

Start with approved documents and record their identifiers, revisions and access rules. Remove obsolete versions from the active collection according to the approved source policy. Preserve historical documents separately when the business needs historical search.

Split documents into passages that retain enough context to be useful. A paragraph containing a warning may depend on a heading or a preceding condition. Ask the document owner to review representative passages. Record the splitting rule and any overlap.

Generate embeddings with the selected model and store them with the passage identifiers. Record the model version, vector dimensions and relevant configuration. A query vector must be compatible with the document vectors under the search system's documented rules.

Keep metadata needed for filtering and verification. A product identifier, document date and access designation can narrow the search. Apply the approved authorization rules before returning protected content. A similar vector does not confer access to the underlying document.

When a source document changes, identify its indexed passages. Replace or retire the old entries according to the approved indexing process. Record the indexing time and verify that the current revision is searchable. Check that obsolete passages no longer appear in ordinary results.

## Compare exact and semantic search

An exact search for a part number can be more reliable for an identifier than a semantic comparison. Two product codes differing by one digit may refer to incompatible parts. Review how the search system indexes punctuation and case in identifiers.

A semantic query can help when a user describes a symptom in ordinary language. For example, a technician may ask about a unit that rattles at startup. The manual may describe vibration during initialization. A relevant passage can connect those descriptions if the model represents them suitably.

Hybrid search combines methods under a documented ranking process. The system may retrieve keyword and vector candidates and combine their rankings. Record which method produced each result when diagnosing a failure. An accurate exact match can still fall outside the final selection.

Ask for clarification when the question lacks a necessary identifier. A user asking how to replace a seal may need to specify the machine. The closest passage in the index cannot establish which machine the user has.

## Test relevance with known cases

Create a set of approved questions and expected source passages. Include exact identifiers, everyday descriptions and questions with no supported answer. Ask a subject owner to verify the answer key. Keep the final test cases separate from examples used to tune the system.

For each query, record the model, index version and returned passage identifiers in rank order. Check whether an approved passage appears in the number of results users actually inspect. If an answer generator receives only three passages, evaluate those three as well as the search interface's longer list.

Suppose eight of ten answerable test questions have a supporting passage in the first five results. The observed success count is eight of ten. Review the two misses and the position of the supporting passage in the successful cases. The small sample does not establish performance for every future query.

Inspect the source of a miss. The document may be absent from the index, its text may have been recognized incorrectly or the passage may have lost its heading. Compare the original source with the indexed text before changing the embedding model.

For an incorrect match, compare the query with the returned passage. Record the specific difference, such as a different product revision. Ask the document owner whether the missing detail should be requested from the user or supplied by an approved filter.

## Review a score threshold

Some applications use a score threshold to decide when to return a result. Ask the developer which score the threshold uses and how the service calculates it. A threshold suitable for one model may not transfer to another.

Use labeled examples to examine the tradeoff. A stricter threshold may exclude irrelevant results while also excluding useful passages. Record the number of accepted and rejected cases and the quality of each group. Include cases where no answer exists in the collection.

If the application answers questions from retrieved passages, test the answer separately. A relevant passage can be misread by the generator. Compare the generated claim with the source and record whether the cited passage supports it. Keep retrieval and generation failures distinct.

Do not convert a raw similarity score into a percentage confidence without a validated method. A score of 0.8 does not generally mean an eighty percent chance that the answer is correct. Explain the score using the selected service's documentation.

## Change the model carefully

A new embedding model can produce vectors in a different space or with different dimensions. Ask the developer whether the collection must be reprocessed. Do not mix old document vectors with new query vectors unless the documented design supports that combination.

Build the candidate index in an approved test environment. Record the source snapshot and configuration. Run the same relevance cases against the baseline and candidate. Examine improvements and regressions by query type.

Measure operational effects as well as relevance. Reprocessing can require service usage and storage. Record the expected workload and approved budget. Check query response time under comparable conditions and ask the owner whether it meets the intended service requirements.

Before switching the application, verify access rules and source freshness in the candidate index. A better ranking cannot compensate for a missing authorization check. Test with approved identities and fictional restricted documents.

## Explain results to users

Show a source title, relevant passage and link where the user's permissions allow. Make the source version visible when the procedure depends on a revision. A user should be able to inspect the supporting text and identify whether it applies.

When the system cannot find a supported answer, provide the approved fallback. It may ask for a product identifier or direct the user to a specialist. Record the query category and the reason for fallback through the approved logging process.

Invite users to report a result that does not answer their question. Ask for the source identifier and the issue without collecting unnecessary personal information. Route the report to the search owner and review the relevant index version.

## Maintain the evidence

Keep the test cases, configuration and review results together. Record which cases were executed and which remain pending. Ask a colleague to reproduce one query and trace its result to the source document.

Review the collection after a source or model change. Check the cases affected by the change and a sample of unchanged cases. Preserve the earlier result so the team can understand the effect of the revision.

Embeddings help a system compare representations of information. Their value for a business depends on the quality of the source collection and the evidence that the search retrieves useful passages for the intended tasks. Maintain the source links and test record alongside the index.

## Calculate a second example

Take a fictional query vector with components (1, 1). Compare it with a document vector (1, 0). The dot product is one. The query length is the square root of two and the document length is one. The cosine similarity is one divided by the square root of two, approximately 0.707.

A second document vector (1, 1) has cosine similarity one with the query. A third vector (1, minus one) has dot product zero and cosine similarity zero. These two-dimensional examples demonstrate the calculation. They do not assign real meanings to the dimensions of a text model.

Vector length can affect a dot-product ranking. If the document vectors are normalized to unit length, the dot product and cosine comparison have a direct relationship for a fixed nonzero query. Check whether the selected index normalizes vectors. Record the actual similarity function in the search configuration.

A distance measure may rank smaller values first, while a similarity measure may rank larger values first. Ask the developer how the service presents its scores. Some services transform a raw score for reporting. Use the documented interpretation rather than assuming that every number is a cosine value.

For a manual check, use a spreadsheet with a few short vectors. Calculate the sum of component products and the square root of the sum of squared components for each vector. Divide the dot product by the product of the lengths when both are nonzero. Compare the result with the approved library using the same inputs.

## Understand what the vector leaves out

An embedding summarizes aspects of the input under the model's learned representation. It does not preserve every detail in a way that can be recovered reliably. Two passages with opposite instructions may share much of their vocabulary and context. Review a case involving a negation before relying on similarity for procedural decisions.

A passage can describe a general rule while a neighboring passage contains an exception. If the index stores them separately, retrieval may return the rule alone. Ask the document owner whether the application should include the surrounding section. Test the resulting context with cases that depend on the exception.

A document can include several topics. Embedding the entire document as one vector may make a specific paragraph hard to retrieve. Splitting it into very small passages can remove context. Compare several approved passage sizes on the same evaluation cases and record the effect on retrieval.

Check the source language and writing conventions. An embedding model may support several languages with different effectiveness. Ask qualified reviewers to verify test cases in each intended language. Record the observed results and any unsupported use.

## Distinguish dimensions from document count

The dimension of a vector is the number of components in that representation. An index with one thousand passages can contain one thousand vectors, each with the same configured dimension. The index also stores identifiers and other metadata needed to associate results with sources.

For a rough storage calculation, multiply the number of vectors by their dimensions and the bytes used for each stored component. A fictional set of one thousand vectors with 256 components stored as four bytes each contains about 1,024,000 bytes of raw components. Actual index storage can be larger because of metadata and search structures.

Ask the system owner about the actual storage format and index overhead. Compression or other representations can change the estimate. Record the assumptions and compare with the service's reported storage. Avoid treating the raw calculation as a provider billing quote.

## Review a failed match

Suppose a query asks about a replacement seal for model A17. The nearest passage describes model A71. Check whether the intended manual was indexed and whether its identifier survived text extraction. Compare the query with the source's exact product code.

If the correct passage is present, inspect the ranked candidates. A keyword field or approved product filter may help distinguish the models. Test the proposed change on other identifiers that differ by one character. Record any cases that become worse.

A search result can be relevant in topic and still lack the required procedure. Ask the subject owner to identify the passage that actually supports the action. Update the evaluation key only with an approved source correction. Preserve the original judgment and its reason.

## Keep the representation reproducible

Record the embedding model identifier, dimensions, input preparation and index version. Include the date of the source snapshot and the document identifiers. If a provider does not expose a fixed model version, record that limitation in the release record.

For an index rebuild, check a sample of stored vectors and source references through the approved tools. Verify that the query path uses the compatible model configuration. Record the tested version and the owner of the deployment decision.

After release, review a sample of reported search failures. Separate missing documents, permission exclusions and ranking errors. Keep the evidence in the approved location and assign the appropriate owner. A search review should identify the component that needs correction before the team changes the model.

## Exact and approximate search

An exact search compares a query with every eligible vector under the chosen measure. For a small test collection, this can provide a reference ranking. A large service may use an approximate nearest neighbor index to reduce search work. The approximate result can omit a neighbor that an exhaustive comparison would include.

Ask the developer which index method and settings are active. Record the version and the number of candidates requested. A change to search effort can affect both response time and the quality of the returned neighbors. Evaluate the settings using the approved test collection.

For a fictional test, an exact search returns five document identifiers. An approximate search returns four of those identifiers and one different identifier. The overlap is four out of five. This measures agreement with the exact ranking for that query. It does not establish that the documents answer the user's question.

Review relevance separately with the subject owner. A mathematically close neighbor can be unsuitable because it concerns the wrong product revision. Record both the index comparison and the business judgment. The two checks can point to different problems.

## Understand training and evaluation

An embedding model learns a representation from data according to its training objective. A model trained for document retrieval may use different input conventions for queries and documents. Check the provider's instructions for the selected task. Google's documentation distinguishes retrieval task types from semantic similarity.

If a team trains a specialized model, ask how the training examples define related and unrelated pairs. A positive pair for one task may be unsuitable for another. For service search, a question and the passage that answers it can form a useful example. A passage on the same broad topic may still be an incorrect answer.

Keep evaluation examples separate from training and tuning material. Record how the examples were selected and who verified their expected results. Test difficult pairs with similar product identifiers. Ask reviewers to examine cases where a topical match fails an important condition.

A model can perform differently across languages or document types. Evaluate the groups relevant to the intended users and report the number of cases in each. A small sample gives limited evidence. Record untested groups before making a broad claim about support.

## Inspect an embedding pipeline

Trace one approved passage from source extraction through text preparation and vector generation. Record the input after preprocessing. A PDF extraction may omit a table heading, and a cleanup rule may remove punctuation from an identifier. These changes can alter the representation before the model runs.

Check truncation behavior with a passage near the supported input limit. Ask the developer which part is retained and how an oversized input is reported. If an important warning falls outside the retained text, revise the approved splitting process and test the resulting passages.

For a changed source, verify that every affected passage is updated or retired. Compare the source version recorded with the retrieved result. A stale vector can lead to an obsolete instruction even when the current document exists elsewhere in the repository.

Keep a small diagnostic record with the query, eligible source identifiers and ranked results. Use fictional or approved content. This allows another reviewer to distinguish a source preparation problem from an index or ranking problem.

For a cosine calculation, check whether either input has zero length before dividing. Record how the implementation handles that case. A missing or invalid vector should receive the documented error treatment and should not silently become a relevant search result.

## See also

- [Testing hybrid search for a business knowledge base](Testing-hybrid-search-for-a-business-knowledge-base.md)

## References

- Google. (n.d.). [Embeddings](https://developers.google.com/machine-learning/crash-course/embeddings). Machine Learning Crash Course.
- Google. (n.d.). [Measuring similarity from embeddings](https://developers.google.com/machine-learning/clustering/dnn-clustering/supervised-similarity). Machine Learning documentation.
- Google Cloud. (n.d.). [Choose an embeddings task type](https://docs.cloud.google.com/gemini/platform/models/embeddings/task-types). Google Cloud Documentation.
