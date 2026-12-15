# Sizing memory for a local language model

A small team wants to run a language model on a workstation for internal document review. The model download size is a useful starting point, but the runtime also needs memory for computation and the conversation context. A model that loads successfully can still run out of memory when a longer document or several concurrent requests arrive.

This example uses simplified estimates and fictional hardware. Check the model card, runtime documentation and actual device capacity before purchasing hardware or deploying a model. Memory requirements depend on the architecture, precision, context length and serving configuration.

## Inventory the hardware

Record the workstation's system memory, available storage and accelerator memory. Identify the accelerator model, driver and runtime support. A graphics device with a large memory capacity may still lack the software support required by the chosen inference engine.

Check the memory available while normal applications are running. The operating system and other programs consume resources. On a shared machine, record the expected concurrent workload and identify who can reserve the device for a test.

Distinguish system memory from dedicated accelerator memory. Some systems share memory between processors, while others transfer data between separate pools. The runtime's placement strategy determines which resources the model uses.

## Estimate model weights

A model's parameter count and representation provide a rough estimate of weight storage. For a dense model with seven billion parameters stored at sixteen bits each, the raw weights require about fourteen billion bytes. This calculation excludes metadata and other runtime allocations.

A four-bit representation would use about three and a half billion bytes for the same number of raw parameter values. A real quantized file can include scales, metadata and some tensors at higher precision. Use the actual model artifact and runtime measurements when planning a deployment.

State whether a figure uses decimal gigabytes or binary gibibytes. One gigabyte is one billion bytes. One gibibyte is 1,073,741,824 bytes. A device utility and a model download page can display different units.

The parameter count alone does not establish quality or speed. Compare models on the team's task with an approved evaluation set. Check the license and intended use before distributing or serving a model.

## Account for context

During generation, many transformer models retain attention key and value tensors in a KV cache. The cache can grow with the number of tokens and active sequences. Its size depends on model architecture and cache representation. Consult the runtime's documentation for the actual allocation behavior.

A longer context can increase memory consumption even when the weights stay unchanged. Record the maximum input and output lengths the application will allow. Include system instructions and retrieved passages when estimating input size.

Concurrency can multiply cache requirements. A runtime may reserve memory in advance or allocate it as requests arrive. Check how the engine handles concurrent sequences and whether it shares any cached prefixes. Measure the intended serving pattern.

## Measure a test run

Install the approved runtime and model artifact through the team's software process. Record version identifiers and configuration. Start with one short request and observe memory before loading, after loading and during generation.

Repeat with representative long inputs and the intended output limit. Use fictional or approved data. Record peak memory, elapsed time and any errors. A short request cannot establish the memory required for a long document.

Test the approved concurrency level in a controlled environment. Monitor the effect on other applications. If the device reaches its memory limit, stop the test through the normal procedure and record the configuration that failed.

Record the runtime's reported allocation and the device utility's observation separately. They may measure different quantities. Keep the units and sampling interval with the result.

## Review placement options

Some runtimes can place part of a model on the accelerator and part in system memory. Check the supported options for the selected engine. Transfers and CPU computation can affect latency. Measure the actual configuration under representative load.

Quantization can reduce weight memory, but available formats and hardware support vary. Evaluate the quality of the quantized artifact on the same tasks used for the original model. Record the exact artifact identifier and quantization method.

If the workload cannot fit, review the business constraints. A smaller model, shorter approved context or lower concurrency may be acceptable. Discuss changes with the application owner and repeat quality and performance checks.

## Document the decision

Keep the hardware inventory, model artifact, runtime version and tested settings with the evaluation. Record the largest successful workload and the observed peak memory. Identify any workload or platform that remains untested.

Choose a capacity margin based on measured variation and the service's reliability needs. Document the owner who approved the margin. Review the estimate when the model, runtime or context limit changes.

Use the results to set an operational limit. Verify that the application rejects or queues requests outside the approved capacity. Record how operators identify a capacity problem and recover pending work.

## Estimate a key and value cache

For a conventional attention layout, a rough uncompressed cache estimate multiplies two tensors by the number of layers, key and value heads, head dimensions, bytes per element, tokens and sequences. The model's configuration determines the actual values. Grouped attention can have fewer key and value heads than query heads.

Consider a fictional model with 32 layers, eight key and value heads, a head dimension of 128 and two bytes per cached element. For one token the estimate is 2 times 32 times 8 times 128 times 2, or 131,072 bytes. For 4,096 tokens and one sequence, the result is 536,870,912 bytes, about half a gibibyte.

For four independent sequences of the same length, the simple estimate is two gibibytes. The calculation excludes weights, temporary tensors, allocator overhead and any other runtime memory. A particular engine may allocate cache blocks differently. Compare the estimate with measured peak usage.

If the architecture uses a different attention mechanism or cache format, consult its documentation. Do not apply the example formula without checking the layout. A sliding window or shared prefix can change the amount retained by the runtime.

## Build a workstation budget

Suppose a workstation has a dedicated accelerator with eight gibibytes of memory. A model artifact occupies four gibibytes on disk. The runtime reports that the loaded weights occupy five gibibytes. Record the observed loaded allocation rather than treating the file size as the device allocation.

During a representative request, the runtime uses another gibibyte for cache and temporary work. The observed total is six gibibytes. The remaining capacity is shared with the display and other applications where applicable. Record the actual free memory while the intended workload is running.

If a second request increases the peak to seven and a half gibibytes, test the longest approved pair of requests before allowing that concurrency. A shorter test may miss the peak during prompt processing. Include the effect of another application using the accelerator.

For a machine with limited accelerator memory, inspect the runtime's supported offload settings. Measure system memory and latency as well as device memory. A configuration that fits can still miss the team's response-time requirement.

Record the exact model file, quantization format and runtime flags. A model name can refer to several artifacts with different memory behavior. Keep the source of the artifact and any integrity information supplied by its publisher.

## Test context limits

Create a set of approved test documents near the expected input lengths. Include the system instructions and any retrieved text when measuring tokens. Character count is an unreliable substitute for the model's token count.

Start with a short prompt and record the time to first output and total completion time. Repeat with a longer input and a fixed output limit. The processing of the input can dominate the initial delay. Record the hardware state and the number of runs.

Test a request that exceeds the application's approved context limit. The application should follow its documented behavior, such as rejecting the request or applying an approved selection rule. Verify that it does not silently discard a required part of a document.

For a document review task, a truncation rule can remove the final approval section. Compare the selected text with the source and confirm that the model receives the material needed for the task. Route incomplete inputs to the designated review path.

Measure concurrent requests separately from sequential ones. Record the queue delay and completion time for each request. If the runtime reserves cache for the maximum configured length, observed memory may differ from the amount calculated using the current prompt alone.

## Compare candidate artifacts

A team may compare a higher-precision artifact with a quantized version of the same model. Use the same approved task set and evaluation criteria. Record output quality, latency and peak memory for each configuration.

A fictional extraction test contains 50 documents with known fields. Count correct fields and documents requiring manual correction. A configuration that uses less memory can increase review time if it makes more mistakes on identifiers.

Inspect errors by document type. A model may handle ordinary prose consistently while misreading short codes. Review representative failures against the source and record which fields were affected.

Choose the configuration using the team's approved acceptance criteria. Document any tradeoff and the owner who approved it. Keep the evaluation results with the model artifact reference so the decision can be reviewed after an update.

## Plan capacity for a shared service

A shared service needs an admission rule for requests. Record the maximum number of active sequences and the queue behavior. Set these limits using measured peak memory and latency under representative load.

If two departments use the same endpoint, identify the expected workload from each. A burst of long requests can delay short requests. Review the service's approved scheduling options with its owner and test them under a controlled load.

Record the response when the service is full. A caller should receive the documented pending or rejected outcome. Preserve the source reference for queued work and check that retries cannot create duplicate business operations.

Monitor memory pressure, failed requests and queue age. A rising queue can reflect longer inputs, slower hardware or increased demand. Compare the current measures with the baseline and investigate the affected workload before changing capacity.

## Review a capacity incident

Suppose a model loads normally in the morning and fails during a long document review. Record the request length, active sequence count and runtime error. Check available device memory and competing processes through the approved monitoring tools.

Compare the failing settings with the last successful test. A changed output limit or model artifact can alter memory use. Reproduce the issue with an approved synthetic input in a controlled environment.

If the service cannot meet the existing limit, follow the documented fallback. The owner may route the work to manual review or an approved alternative. Record the decision and verify that pending documents remain accounted for.

Keep the incident evidence with the capacity report. Update the test set to cover the conditions that caused the failure. Repeat the release checks after a correction and retain the observed result.

## Read a model artifact's configuration

The model configuration can identify layer count, attention heads and hidden dimensions. Review the model card and configuration from the approved publisher. Record the revision used. A model family may contain several sizes with different cache requirements.

For grouped attention, distinguish query heads from key and value heads when the configuration specifies both. Using the query head count in the simple cache estimate can overstate the cache. Verify the actual architecture and any runtime-specific representation with the engine documentation.

Check the precision of the cache separately from the weights. A four-bit weight artifact does not establish that the cache uses four bits. Record the configured cache type and measure the resulting memory. A different cache representation can affect compatibility and quality.

For mixture models, the number of parameters used for a token may differ from the total stored parameters. Determine which weights the runtime keeps resident. Base the storage and memory estimate on the actual artifact and placement rather than the active parameter count alone.

## Measure memory over a request

Record memory at idle, after loading, during input processing and during generation. A sampling tool can miss a brief peak. Use the runtime's supported peak measurement where available and document the tool's limitations.

Run the same test several times under the approved conditions. Record whether the model was already loaded. A cold start can include loading time and temporary allocations that differ from a warm request.

For a fictional test, the idle device has one gibibyte in use. Loading the model raises usage to six, and a long request raises it to seven. The incremental memory attributable to the test is approximately six gibibytes under these observations. Check for other processes before attributing the entire change to the model.

Observe the system memory and storage activity as well. An offloaded configuration may use substantial host memory. Record whether the system begins paging during the test. Consult the owner before running a load that could disrupt other work.

## Choose a test matrix

Create rows for the approved model artifacts and columns for context length, output limit and concurrency. Begin with the minimum supported workload. Increase one dimension at a time in the controlled environment and record peak memory and latency.

Include a request near the maximum allowed input length and one that generates the full permitted output. A short answer to a long prompt exercises a different phase from a long generation. Record the actual token counts reported by the runtime.

When the test fails, capture the safe error information and configuration. Check whether the failure was device memory exhaustion, system memory pressure or a runtime limit. These conditions can require different remedies.

Review results with the service owner. Choose limits that satisfy the approved quality and response-time requirements with a documented capacity margin. Repeat the test after changing the runtime, model revision or hardware.

## Record the operating limit

For each supported device class, document the tested artifact, context limit and maximum active requests. Include the queue policy and the expected response when capacity is unavailable. Identify who can change those settings.

Verify that the deployed configuration matches the tested configuration. Run the authorized acceptance case and record the result. If a different device is introduced, repeat the relevant tests before adding it to the supported inventory.

Keep the measurement record with the deployment version. When users report slow responses, compare their workload with the tested limits. Review queue delay, input length and competing resource use before deciding whether more hardware is needed.

## Compare local and hosted capacity

A team may consider a hosted service when a local device cannot meet the workload. Compare the approved options using the same task set and response-time requirement. Record local hardware and maintenance costs separately from hosted usage charges.

Review data handling with the service owner. A local runtime can still send information to external logging or update services depending on configuration. Inspect the actual deployment and its network dependencies through the approved process.

For a hosted option, confirm the service's data handling terms and permitted document types. Record the endpoint and model version used for evaluation. A comparison should include the work required to review incorrect results and operate the fallback process.

If sensitive documents cannot leave the approved environment, record that constraint in the decision. Evaluate a smaller local model or a narrower task with the owner's approval. Repeat quality checks after changing the scope.

## Understand a failed estimate

A weight estimate may be too low because the runtime stores some tensors at higher precision or allocates additional buffers. Review the engine's memory report and compare it with the measured total. Record any allocation that the available tools cannot identify.

A cache estimate can be too high when the engine uses a bounded window or shares a prefix across requests. Check the implementation's documented behavior. Measure workloads with different prefixes to determine whether the shared case represents ordinary use.

For a device used for display, available memory can change while other applications run. Record the observed range during normal work. Ask the owner to define a capacity margin and an operational response when free memory falls below it.

## Maintain the capacity record

Store the test inputs or approved references, actual token counts and observed memory peaks. Record the device driver and engine versions. Keep the results for failed configurations so a later operator knows which limits were encountered.

Review the capacity record after a model update. Even an artifact with a similar parameter count can have a different architecture or cache layout. Repeat the representative long-context and concurrency cases before approving the new configuration.

When a user requests a larger context limit, estimate the additional cache and test it with the approved workload. Document the effect on other users and the queue. Obtain the service owner's approval for the revised operating limit.

## Compare estimates with measured latency

Memory fit establishes one part of capacity. A CPU-offloaded model may complete a request slowly enough that the queue grows. Record input processing time, generation time and total elapsed time where the runtime exposes them. Keep the units consistent.

For a fictional service, ten requests arrive each minute while the device completes eight. The queue grows by approximately two requests per minute during that interval. A memory-safe configuration can therefore fail the service's response-time target. Measure the arrival pattern and service capacity before changing the admission limit.

Repeat the test after a change to the placement strategy. Record quality results, memory and latency together. Choose the supported configuration with the service owner and document the workload for which it was approved.

## Verify the deployment settings

Compare the running service configuration with the approved test record. Check the model revision, context limit and concurrency setting. A change to any of these can affect the peak allocation. Record the deployed values through the team's configuration management process.

When the device is shared, confirm the agreed reservation or scheduling arrangement with its owner. Repeat the acceptance request under the expected shared workload and record the observed result.

For a shared workstation, record the conditions under which the estimate was measured. An application update can change background memory use. Repeat the capacity check after a material change to the device's normal workload and update the approved limit if necessary.

Include the measured free memory at the start of each run. If another process uses the accelerator during testing, record that workload and repeat the measurement under the approved conditions. Keep the measurement method with the results.

## See also

## References

- Hugging Face. (n.d.). [Quantization overview](https://huggingface.co/docs/transformers/quantization/overview). Transformers documentation.
- Hugging Face. (n.d.). [KV cache](https://huggingface.co/docs/transformers/kv_cache). Transformers documentation.