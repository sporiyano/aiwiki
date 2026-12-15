# Choosing between prompting, retrieval and fine-tuning

A small manufacturer wants an assistant that explains its current service procedures. The team already has approved manuals, but the procedures change as equipment is revised. A developer proposes training a model on the manuals. Before choosing an approach, the team needs to distinguish the knowledge that must stay current from the behavior the assistant should learn.

## Start with the failure

Collect examples of questions the assistant should answer. Identify the approved source for each answer and the person who owns it. Include a question about a recently changed procedure. Record whether the system lacks the information, misunderstands the request or fails to follow an instruction.

These problems can require different interventions. A prompt can clarify the requested task and response format. Retrieval can supply relevant source passages at request time. Fine-tuning changes a model through additional training on examples. The appropriate choice depends on the observed failure and the available evidence.

Microsoft describes retrieval augmented generation as combining search with a language model to use organizational data. Its guidance distinguishes adding current knowledge from changing behavior through fine-tuning. Review the current documentation for the selected service and model before planning an implementation.

Keep the intended scope explicit. An assistant that drafts answers for a technician has a different risk profile from a system that gives customers binding instructions. Record who reviews the response and which decisions remain outside the assistant's authority.

## Try a clear prompt

Begin with an approved model and a small set of verified examples. State the task, audience and required output. Include the source passage when the request depends on a specific rule. Ask the model to identify missing information rather than inventing it.

For a fictional service procedure, provide the current paragraph explaining when a supervisor must approve a replacement. Ask the assistant to describe the next step for a request above the threshold. Check the response against the paragraph and the approved test key.

If the response omits the approval condition, examine the prompt and source presentation. The instruction may have placed the condition far from the task. Revise the prompt in a controlled test and compare it with the original on the same cases.

A prompt is a practical starting point when the relevant material is short and can be supplied reliably. Ask who will select the source passage during ordinary work. A process that depends on an expert finding the correct passage for every question may need a different retrieval design.

## Add retrieval when sources must be found

A retrieval workflow searches an approved collection and supplies selected passages to the model. The collection needs an owner, versioning and a process for updating or removing documents. Record which source locations the system may index.

Prepare a small collection of current manuals. Preserve document identifiers and revisions with the passages. Ask the developer how the index handles a changed manual. Verify that a query can retrieve the new revision and that obsolete passages are excluded under the approved rules.

Check authorization before sending content to the model. A service account's ability to index a document does not grant every user access to it. Test the intended user roles with fictional restricted documents and inspect the retrieval boundary.

Retrieval introduces failure modes. The right document can be missing from the index, split at an unhelpful boundary or ranked below a similar passage. Record which passages were supplied when investigating an incorrect answer. Compare the source collection, search results and generated response separately.

A retrieval system can also return an irrelevant passage when no answer exists. Include questions outside the collection's scope in the test set. Define the expected response when the available sources do not support an answer.

## Consider fine-tuning for stable behavior

Fine-tuning uses training examples to modify a model for a target task. The training method, supported models and requirements depend on the provider. Ask the model owner to identify the behavior that prompting and other application controls have not adequately addressed.

A business might examine fine-tuning when it has many approved examples of a consistent classification task. The examples need clear labels and a review process. A set of contradictory examples can teach inconsistent behavior. Review the source rights and permitted use of the training data.

Keep a held-out evaluation set that was not used for training or tuning. Record the dataset version, model version and training configuration. Compare the candidate with a simpler baseline using the same evaluation criteria.

Do not assume that training provides a reliable store of current policy facts. A procedure can change after training. The business still needs a method for supplying or checking the current rule. Ask the owner how outdated behavior will be identified and corrected.

Record the operational cost of maintaining the model. Training, evaluation and deployment can require resources and specialist support. Obtain current provider terms and approved budget estimates before committing funds.

## Compare approaches on one task

Choose a representative set of questions with approved answers and source references. Include routine cases, exceptions and missing information. Record which cases were used to develop the prompt or prepare training data.

For the prompt baseline, supply the required source material using the approved method. For retrieval, let the system select passages from the test collection. For a fine-tuned candidate, record the exact model and any source context supplied at inference time.

Compare factual correctness and required actions. Record whether the answer cites the applicable source. For retrieval, also record whether the right passage reached the model. A wrong answer can result from a retrieval miss or from misreading a correct passage.

For a fictional evaluation, ten questions may produce eight acceptable prompt answers and nine acceptable retrieval answers. Examine the differing cases. If the retrieval failure involves an important warning, the overall count alone does not establish readiness.

Record review time and operational effort. A method that generates a useful draft but requires extensive source maintenance may still be appropriate. Ask the owner to evaluate those costs against the intended scope and available staff.

## Test a policy update

Change a fictional procedure in the approved test collection. Record the effective date and new source version. Ask the team to update the prompt context or retrieval index through its documented process.

Ask the same question before and after the change. Check the answer against the version that applies at each time. Record how long the update took to reach the tested workflow. A stale index or cached answer can continue presenting an old rule.

For a fine-tuned model, test whether it repeats the earlier instruction when given the new source. Ask the model owner to review any conflict. The application's approved source and review rules should determine which instruction governs the current answer.

Keep the earlier evaluation record. A later correction does not establish that the previous configuration used the new policy. Record the deployed configuration and the date of the change.

## Review combinations and boundaries

A system can combine prompting, retrieval and a tuned model. Document the responsibility of each component. A prompt may specify response format, retrieval may provide current policy and a tuned model may support a stable task behavior.

Test each boundary. Check that the retrieved material is authorized for the user and that source identifiers survive into the answer record. Review how the model handles conflicting sources. Ask the process owner to establish which document version has authority.

If the system uses tools, review their permissions separately. A model's suggestion to update a record does not authorize the update. Use the application's approved confirmation and access controls for any action.

Document the fallback when a component fails. A retrieval outage may leave the model without the current procedure. The approved response may be to direct the user to the source system. Test the failure path without exposing restricted material.

## Prepare a decision record

Summarize the observed failure, candidate approaches and test evidence. Include source versions, model identifiers, evaluation scope and material limitations. Record the decision owner and the date of approval.

For a limited pilot, define the users and tasks included. Ask reviewers to record unsupported claims and time spent correcting drafts. Set a review date and identify the conditions that would require pausing the pilot.

A colleague should be able to trace one test answer to its source and configuration. Ask them to examine a failed case as well as a successful one. Resolve missing evidence before expanding the workflow.

## Maintain the chosen approach

Assign owners for source updates, evaluation cases and model changes. Review the workflow when a procedure changes or the provider changes the available model. Record the effective dates and repeat the affected tests.

Keep the evaluation set current without deleting inconvenient failures. Retire obsolete cases with a reason and preserve their history. Add new cases when a verified incident reveals a gap.

Review the decision when the task changes. An approach suitable for drafting internal notes may need different controls before direct customer use. Record the new scope and obtain the required approval before changing the workflow.

## Diagnose the source of an incorrect answer

Trace one failed question through the system. Record the user request, approved source, actual context and generated response. Ask whether a correct answer was possible from the context the model received. This separates missing information from a failure to use information that was present.

Suppose the manual says a service interval changed from six months to four. The model answers six months. If the old passage was supplied, examine the source update and retrieval process. If the new passage was supplied clearly, review the prompt and the model's handling of conflicting context.

A fine-tune based on old examples may also influence the answer. Test the same request with the approved current source and record the result. Ask the model owner whether the behavior can be corrected through the application's source and review rules. Avoid assuming that another training run is the first necessary action.

If the question is ambiguous, the appropriate response may be a request for the equipment revision. A model cannot infer a customer's exact device from a general description. Include this case in each candidate's evaluation and check whether it requests the missing detail.

## Estimate maintenance work

For prompting, identify who updates the instruction and who selects the source context. If an expert must manually find a paragraph for each request, include that time in the workflow estimate. Record how the expert verifies the applicable revision.

For retrieval, estimate the work of maintaining source connectors, permissions, indexing and evaluation. Ask the system owner how often documents change. A collection with daily revisions may require a different update process from a stable handbook.

For fine-tuning, estimate the preparation and review of training examples. Include evaluation after a model or task change. Ask the provider or authorized developer for current service requirements and costs. Record the assumptions and date of the estimate.

Compare the expected review effort for each candidate. A technically capable system can require substantial human correction. Measure the time to an approved result on the same test tasks. Keep setup and ongoing maintenance costs separate.

## Choose a limited first implementation

A small business may have a handful of stable procedures and an experienced reviewer. Begin with the simplest approved arrangement that supports the required tasks. Record the scope and a reason for the choice. Expand when evidence shows where the current process fails.

For a larger collection, identify a narrow document set with a reliable owner. Test retrieval on that set before adding more sources. Review the quality of source metadata and access rules. A larger index can introduce similar but conflicting documents.

If a specialized output format is the main problem, test an approved schema or examples first. Check whether the application can validate the result. Fine-tuning may be considered when the required behavior remains inconsistent and suitable training data is available.

Document the conditions that would change the decision. A new source collection, a different audience or a higher consequence of error may require another evaluation. Keep the original decision record so the team can compare assumptions over time.

## Review an example decision

A fictional repair firm has a current policy document and several hundred historical cases. Its first task is to answer questions about the current policy. The firm tests a prompt with the policy passage supplied by a reviewer. The answers are useful, but finding the passage takes several minutes per question.

The team then tests retrieval against the approved policy collection. It records whether the correct passage reaches the model and whether the answer preserves exceptions. If retrieval fails on device revisions, the team can investigate metadata and query handling before expanding the collection.

The historical cases may support a separate classification task. The owner would need to review their labels and rights before considering training. The existence of many cases does not establish that fine-tuning will improve the policy-answering task.

Keep the two decisions separate. A technique appropriate for classifying historical cases may be unnecessary for answering questions about a current policy. Record evidence for each task and review the cost of supporting both.

## Evaluate training data before committing

For a proposed fine-tune, inspect a sample of input and target pairs. Ask the process owner to verify the target response. Check whether two examples with similar inputs give conflicting outputs because a policy changed. Record the applicable version or remove obsolete examples through the approved data preparation process.

Check for leakage between training and evaluation sets. Several records may be variations of the same customer case. If near-duplicates appear in both sets, the evaluation can overstate performance on new work. Group related examples according to the approved selection rule and record how the split was made.

Ask the data owner whether the organization has permission to use the examples for the proposed training service. Review handling of confidential information and the provider's current terms. Keep the approval with the dataset version. A dataset approved for internal reporting may need a separate review for external processing.

Define a baseline before training. Record the exact prompt, source material and review procedure. Evaluate the tuned candidate on the held-out cases and compare the results by requirement. Record critical failures even when the candidate has a higher average score.

## Plan a source refresh

For retrieval, specify the maximum acceptable delay between an approved source change and its availability to the application. Ask the document owner how urgent corrections are communicated. Record the indexing status and the time of a successful refresh.

Test removal as well as addition. A withdrawn procedure should no longer be returned in ordinary searches under the approved rule. Check the source identifier in retrieved results and any cached answers. Record the observed behavior after the documented update interval.

For a prompt that embeds source text, identify the templates that contain copies of policy. When the policy changes, update the templates through the approved process and repeat the affected tests. A central source update will not automatically replace copied text.

## Review the fallback cost

A system can defer an answer to a human when source evidence is insufficient. Estimate how many requests reach that fallback during the pilot. Record the time required for a reviewer to resolve them and the source of the estimate.

Compare the fallback load across candidates. A system that asks for clarification on every request may avoid invented answers while creating an impractical workload. Examine whether the missing information is genuinely needed. Improve the approved input or source collection where the evidence supports it.

Keep the fallback available during rollout. Tell users how to reach the responsible team and what information to provide. Review unresolved cases and assign ownership according to the service procedure.

## Revisit the architecture decision

A change in model availability, document volume or access policy can alter the original choice. Review the decision record and identify which assumptions changed. Repeat the affected tests using the current approved sources and configuration.

Preserve the earlier decision and the reason for the revision. Ask the owner to approve any change in scope or authority. A system that previously drafted internal material needs a separate review before it can make decisions that affect customers.

## Consider distillation separately

Distillation trains a smaller model using outputs or other signals from a teacher model under a chosen training method. Google describes distillation among techniques for adapting language models. Ask the developer which method is proposed and which capabilities the smaller model must retain.

A smaller model may offer operational advantages in a particular deployment. Measure those advantages on the intended hardware or service. Compare latency, approved quality criteria and operating costs with the baseline. Record the conditions and avoid assuming that model size alone determines the outcome.

Review the teacher outputs before using them as training material. They may contain errors or content the business is not authorized to reuse. Ask the data owner to approve the source and usage. Keep evaluation examples separate and include cases where the teacher itself failed.

For a service procedure, test whether the smaller model preserves exceptions and approval conditions. A model that reproduces the teacher's general style may lose a detail important to the task. Record failures by requirement and review the proposed deployment scope.

If the candidate does not meet the approved criteria, retain the baseline or the manual process. Document the decision and identify the evidence needed for another evaluation. A new training method does not remove the need to maintain current source material.

## Review the source of truth

When a model's general knowledge conflicts with a current business rule, the application needs an explicit source policy. Identify the authoritative document and the person responsible for resolving conflicts. Record effective dates and the intended audience for each rule.

Test a question for which two manuals contain different values. The correct answer may depend on the equipment revision or date. Ask the system to request the missing identifier when the source cannot establish which rule applies. Review the cited passage and the resulting action.

For each architecture, record how an authorized correction reaches users. A changed prompt, refreshed index and new model deployment have different release steps. Test the relevant path and verify the active version after approval.

For a source that has been withdrawn, check the applicable retrieval and cache paths. Record whether the old answer remains available and who owns the correction. Verify the updated behavior before closing the source-change review.

Record the effective policy version alongside the model and index versions in the release record.

When a new source is introduced, ask its owner to confirm the intended audience and update schedule. Test a question that requires the new material and one that should remain governed by an existing source. Record both results before expanding the collection.

## See also

- [Testing hybrid search for a business knowledge base](Testing-hybrid-search-for-a-business-knowledge-base.md)

## References

- Microsoft. (n.d.). [Retrieval augmented generation and indexes](https://learn.microsoft.com/en-us/azure/foundry/concepts/retrieval-augmented-generation). Microsoft Learn.
- Google. (n.d.). [LLMs: Fine-tuning, distillation, and prompt engineering](https://developers.google.com/machine-learning/crash-course/llm/tuning). Machine Learning Crash Course.
