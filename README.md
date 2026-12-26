# Self-Learning AI Agent

A small coding agent that solves Python problems, checks its own code with tests, and keeps a memory of past problems. The question behind the project: **does that memory make it better on problems it has never seen?**

**Answer so far: no.** On 100 unseen problems it scored 70% without memory and 64% with it.

## How it works

1. **Solve:** a local model (`qwen2.5-coder:3b`, run with Ollama) reads a problem and writes Python code.
2. **Check:** the code runs in a separate process with a 5-second limit. The model sees only the first test. The others stay hidden, so it cannot hardcode the answers.
3. **Remember:** the agent stores 120 training problems. If it passed, it keeps its own code. If it failed, it stores the correct solution from the dataset.
4. **Recall:** for a new problem, it finds the 2 most similar stored problems (TF-IDF and cosine similarity) and adds them to the prompt.

"Learning" here means learning through memory. The model's weights are never changed.

## Results

Data: [MBPP](https://huggingface.co/datasets/google-research-datasets/mbpp) (sanitized version).

| Problems not used for memory | Without memory | With memory |
|---|---|---|
| Validation (43) | **81%** (35/43) | **67%** (29/43) |
| Test (random 100) | **70%** | **64%** |

On the test set, memory fixed 9 problems and broke 15. That gap alone could be chance (sign test, p = 0.31). Across both sets it fixed 11 and broke 23 (p = 0.06), so memory did not help and may have hurt.

### What went wrong

- **A closer match did not mean a better example.** When the best similarity score was 0.5 or higher, memory fixed 4 problems and broke 18. Below 0.5, it fixed 7 and broke 5.
- **Most failures could have been caught.** Without memory, 26 of the 30 test failures failed the one test the agent was shown, but it never checked before answering.

## Limitations

- Each problem was run once per setting, and the model's answers vary between runs.
- The final test used a random sample of 100 of the 257 test problems (seed 42), to save time.
- TF-IDF matches words, not meaning, so a recalled example can look similar but need a different solution.
- MBPP is public, so the model may have seen some of these problems during its training.
- Only one small model was tested.

## Next steps

- Let the agent run the visible test and retry before answering
- Search by meaning, using embeddings
- Run each problem several times
- Try a larger model

## Run it

1. Install [Ollama](https://ollama.com), then run `ollama pull qwen2.5-coder:3b`
2. `pip install -r requirements.txt`
3. Open `agent.ipynb` and run the cells from top to bottom

The code written by the model runs on your computer. The separate process and time limit are not a full security sandbox.

## Files

- `agent.ipynb`: the full project
- `*_baseline.json`, `*_memory.json`: every answer, with pass or fail and the error

## Author

Aboli Wanare, final-year B.E. Artificial Intelligence & Data Science
