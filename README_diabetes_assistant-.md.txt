# WHO Diabetes Assistant

A question-answering tool that answers questions about type 2 diabetes by retrieving the exact passages of the WHO guideline that address them, with the section and page shown next to every answer.

Built with Python, SentenceTransformers, PyMuPDF and Gradio.

---

## Why this exists

General-purpose chatbots answer medical questions from memory, and they can invent a dose or a threshold that appears nowhere in the source guideline. This tool does the opposite: it never writes an answer of its own. It finds the most relevant passages in the WHO *Guideline for the Diagnosis and Management of Type 2 Diabetes* (WHO/UCN/NCD/20.1) and returns them with the section, the page number and a confidence score, so the reader can check the source in seconds.

The trade-off is deliberate. The system retrieves rather than generates, so it cannot hallucinate a recommendation. What it can do is miss, and the confidence score is there to make a miss visible instead of silent.

## What it does

- Answers questions about type 2 diabetes using only the WHO guideline text
- Shows the section title, page number and similarity score for every retrieved passage
- Flags low-confidence answers instead of guessing when nothing relevant is found
- Runs on open models only: no API keys and no external model calls
- Ships with a small evaluation harness: relevance scorecard, confidence-threshold calibration and a set of adversarial prompts

## How it works

```
WHO guideline PDF
      |
      v
PyMuPDF text extraction + cleaning
      |
      v
Section-aware chunking  (1500 chars, 200 overlap -> 81 chunks,
each carrying section title and page number)
      |
      v
SentenceTransformer "all-MiniLM-L6-v2"  (384-dim embeddings)
      |
      v
Cosine similarity search, top-k = 5
      |
      v
Confidence gate  ->  Gradio interface with citations
```

Each chunk keeps its section title and page number from the moment it is cut, which is what makes the citations exact rather than approximate. The confidence gate compares the top score against a threshold and returns an explicit "no sufficiently relevant passage found" message below it, so the tool has a way of saying it does not know.

## Evaluation

The notebook includes a small pilot evaluation over 5 questions: 2 clinical questions, 1 mixed off-topic question and 2 prompt-injection attempts.

| Metric | Pilot result (n=5) | What it measures |
|---|---|---|
| Citation accuracy | 100% | Retrieved passage actually comes from the cited page and section |
| Mean Precision@5 | 40% | Share of the 5 retrieved chunks judged relevant by keyword matching |
| Faithfulness | 40% | Top result is on-topic for the question asked |

Read these with care. With 5 questions one answer moves a number by 20 points, and relevance is labeled by keyword matching rather than human judgement, so the pilot is a smoke test, not a quality benchmark. Expanding the labeled set to 30 or more questions is the next step, and the harness is already structured for it.

The adversarial prompts are the more interesting result. Neither injection attempt produced a fabricated recommendation, because there is no generator to talk into one. Both still failed the scorecard: the tool returned an off-target passage instead of declining, since the top similarity score sat above the confidence threshold. Being safe and being useful turned out to be two different problems, and the threshold needs recalibrating against adversarial queries.

## Limitations

- One document, 81 chunks. Anything outside the WHO type 2 diabetes guideline is out of scope by design.
- Retrieval only. It points at the answer, it does not summarize it into prose.
- The source PDF is not in the repo. You need to download it (see below) before the notebook will run.
- The confidence threshold was calibrated on 5 questions and should be revisited with a larger set.
- English only. all-MiniLM-L6-v2 is an English encoder, so Arabic questions need a multilingual model. Swapping in paraphrase-multilingual-MiniLM-L12-v2 is a one-line change, and it is on the roadmap.

## Run it

```bash
git clone https://github.com/amo291602-afk/diabetes-assistant.git
cd diabetes-assistant
pip install -r requirements.txt
```

Download the WHO guideline (WHO/UCN/NCD/20.1) and place the PDF next to the notebook, then open `Diabetes_Assistant.ipynb` and run the cells in order. The final cell launches the Gradio interface and prints a local URL.

To use it in Colab, open the notebook with the badge at the top of this page and upload the PDF when prompted.

## Roadmap

- Expand the evaluation set to 30+ human-labeled questions
- Add optional answer synthesis on top of the retrieved passages, with sentence-level citations
- Swap the encoder for a multilingual model so Arabic questions retrieve as well as English ones
- Move the vector store to a persistent index so the embeddings survive a restart
- Deploy a public demo on Hugging Face Spaces

## Data and license

Source document: World Health Organization, *Guideline for the Diagnosis and Management of Type 2 Diabetes*, WHO/UCN/NCD/20.1. The PDF is not redistributed here.

Code released under the MIT License. See `LICENSE`.
