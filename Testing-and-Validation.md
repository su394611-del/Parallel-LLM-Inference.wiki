# Testing and Validation

## 1. Syntax and data integrity

```powershell
python -m py_compile parallel_llm_inference.py parallel_llm_inference_corrected_kaggle.py
python -m json.tool Parallel_LLM_Inference_Colab_Kaggle.ipynb > $null
```

These commands verify script syntax and notebook JSON structure. The offline run below also checks that the sample JSONL can be processed.

## 2. Offline functional smoke test

```powershell
python parallel_llm_inference.py --mock --devices cpu cpu --input reviews.jsonl --output results_mock.jsonl --batch-size 4 --worker-timeout 120
```

This checks worker lifecycle, batch queueing, stable ordering and file writing, but **not** actual Qwen behavior. Separate real GPU tests require installed Transformers, network/cached model and supported CUDA hardware.

## 3. Failure-mode tests to consider

- Invalid JSON line and missing text field
- Empty input file
- Unavailable/duplicate CUDA device assignment
- Worker timeout and out-of-memory failure
- Unexpected model output containing a sentence instead of a label
- Repeated invocation with outputs sent to separate paths

Avoid treating synthetic data or keyword mock output as model evaluation evidence.
