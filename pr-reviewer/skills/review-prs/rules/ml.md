# ML rules

Applies to training, evaluation, feature and inference code, notebooks, model artifacts, and code that builds prompts for or calls an LLM.

- **ML-1** No leakage between training and evaluation data. Split before fitting any preprocessing (scalers, encoders, vocabularies); split by time for time-ordered data such as transactions, and by user when the same user appears many times.
- **ML-2** Results are reproducible: seeds set, the data snapshot or query pinned, and the model artifact tagged with the code version and config that produced it.
- **ML-3** A change to a model, its features, or a prompt comes with an evaluation on a fixed held-out set, compared with the current baseline, and the numbers are in the PR description. A prompt change without an eval run is a finding.
- **ML-4** Inference loads the model once per process, not per request; validates its input; and has a defined behaviour when the model is unavailable, slow, or below a confidence threshold.
- **ML-5** LLM calls have a timeout, bounded retries and a token limit; the output is parsed into a typed model and validated before use; user data placed in a prompt is treated as untrusted (it cannot change the instructions or trigger tools on its own); prompts and responses holding personal data are not logged.
- **ML-6** Notebook code doesn't run in production. Logic used by a service moves into a module with tests; a notebook in the PR only explores or reports.
