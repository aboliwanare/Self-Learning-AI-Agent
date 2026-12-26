# Self-Checking AI Coding Agent

A small agent that writes Python code, tests its own answer, and starts again if the test fails. It runs on a local 3B model.

**Result: 64% → 76% on 157 problems it had never been tested on.**

This project began as a *self-learning* agent with a memory of past problems. Memory did not help, so I studied the failures, found that the agent never checked its own answers, and built that instead. Both experiments are below.

## How it works

1. **Solve:** a local model (`qwen2.5-coder:3b`, run with Ollama) reads a problem and one example test, then writes Python code.
2. **Check:** the agent runs that one visible test in a separate process with a 5-second limit.
3. **Retry:** if the test fails, it throws the code away and writes a new answer, up to 2 more times.
4. **Score:** hidden tests, which the agent never sees, decide whether the final answer is correct.

The model's weights are never changed.

## Final result

Data: [MBPP](https://huggingface.co/datasets/google-research-datasets/mbpp) (sanitized version), using the 157 test problems not used in any earlier experiment.

| Method | Solved |
|---|---|
| First answer only | 101/157 (64%) |
| **With self-checking** | **120/157 (76%)** |

## Experiment 1: memory (did not help)

The agent stored 120 training problems with working solutions. For each new problem, it added the 2 most similar ones to the prompt (TF-IDF and cosine similarity).

| Problems | Without memory | With memory |
|---|---|---|
| Validation (43) | **35 (81%)** | 29 (67%) |
| Test sample (100) | **70 (70%)** | 64 (64%) |

- Across both sets, memory fixed 11 problems and broke 23 (sign test, p = 0.06).
- A closer match was not a better example. When the best similarity score was 0.5 or higher, memory fixed 4 problems and broke 18.
- Without memory, 26 of the 30 failures in the test sample failed the one test the agent could already see. That led to experiment 2.

## Experiment 2: retrying

Compared on 163 development problems (training and validation), with up to 2 retries:

| Method | Solved |
|---|---|
| First answer only | 116 (71%) |
| Retry after seeing the error | 120 (74%) |
| **Start again without seeing the error** | **130 (80%)** |

Starting again did better, so it was chosen before the final test. One possible reason is that a small model stays stuck on its first idea when it sees its own wrong code. I have not tested that.

## Limitations

- Self-checking gets up to 3 attempts, while the baseline gets 1. The gain comes from extra attempts plus a test that shows when to try again.
- It needs at least one example test for each problem.
- Each experiment was run once, and the model's answers vary between runs.
- MBPP is public, so the model may have seen some problems during its training.
- Only one small model was tested.

## Next steps

- Let the agent write its own extra tests
- Compare with a larger model
- Search memory by meaning, using embeddings

## Run it

1. Install [Ollama](https://ollama.com), then run `ollama pull qwen2.5-coder:3b`
2. `pip install -r requirements.txt`
3. Open `agent.ipynb` and run the cells from top to bottom

The code written by the model runs on your computer. The separate process and time limit are not a full security sandbox.

## Files

- `agent.ipynb`: the full project
- `final_selfcheck.json`: final test answers
- `*_baseline.json`, `*_memory.json`: answers from the memory experiment
- `od_exp.ipynb`: early practice notebook

## Author

Aboli Wanare, final-year B.E. Artificial Intelligence & Data Science
