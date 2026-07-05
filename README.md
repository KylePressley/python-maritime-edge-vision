# python-maritime-edge-vision

This is my final project for CS543/ECE549 (Computer Vision) at UIUC, done with my teammate Joshua Nelson. The full write-up and grading happened through the class, this repo is the code and results.

## What this project does

We took 7,000 images of ships from the SeaShips dataset (six ship types: ore carrier, bulk cargo carrier, general cargo ship, container ship, fishing boat, passenger ship) and asked a simple question: **if you had to run ship detection somewhere with no reliable internet connection, how much worse would your results be compared to using a big cloud AI model?**

To test this we ran the same 210 images through two groups of models:

- **Cloud models** (need internet, bigger and more accurate): GPT-4o, Gemini, Claude
- **Edge models** (can run locally on a laptop or small device, no internet needed): YOLOv8n, Qwen2-VL

Each model had to answer: is there a ship in this image, what type is it, and which way is it facing.

We also pulled in four classical computer vision features from earlier homework in the course (aliasing/MSE, Harris corner density, PCA orientation, LAB color contrast) and used them to check *why* models got things wrong, not just how often.

## Results (see `cs543-fp-results.ipynb`)

| | Cloud models (avg) | Edge models (avg) |
|---|---|---|
| Detects a ship at all | 98.9% | 81.7% |
| Gets the ship type right | 45.7% | 31.0% |

The gap is real but smaller than people usually assume, and the failure analysis shows the same images that trip up the small edge models also trip up the big cloud ones (low contrast against the background, unusual angles), which means the failure isn't really about model size, it's about the image itself being hard.

## Why this matters for defense-relevant work

A lot of real-world tactical and maritime domain awareness systems can't count on a live connection to a large cloud model. This project is a small, honest test of what you actually lose (and don't lose) by running vision models at the edge instead of the cloud, using a real dataset and real numbers instead of a guess.

## Repo contents

- `cs543-fp.ipynb` - loads the SeaShips dataset, parses annotations, builds the 210-image evaluation subset, extracts the four classical CV features
- `cs543-fp-cloud.ipynb` - runs the cloud models (GPT-4o, Gemini, Claude) on the evaluation subset
- `cs543-fp-edge.ipynb` - runs the edge models (YOLOv8n, Qwen2-VL) on the evaluation subset
- `cs543-fp-results.ipynb` - combines everything, computes accuracy, and does the failure analysis
- `cs543-fp-qualitative-cases.ipynb` - visual examples of where models agreed and disagreed
- `seaships_eval_features.csv`, `edge_model_results.csv`, `cloud_model_results.csv` - saved outputs from each stage so you don't have to re-run the slow parts

## Running it

You'll need the SeaShips7000 dataset (images + XML annotations) in a `SeaShips7000/` folder next to the notebooks. Run the notebooks in this order: `cs543-fp.ipynb` -> `cs543-fp-cloud.ipynb` and `cs543-fp-edge.ipynb` (either order) -> `cs543-fp-results.ipynb`.

Cloud model notebooks need API keys for OpenAI, Google, and Anthropic. The edge notebook needs a GPU to run in a reasonable amount of time but will fall back to CPU.

Note: the final written report PDF is not included in this repo on purpose, it's kept private since it contains full course write-up formatting.
