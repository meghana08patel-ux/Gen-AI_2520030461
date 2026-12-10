Week 10: BERT vs GPT-2 vs FLAN-T5 --- Transformer Comparison

Overview
This notebook compares three Transformer model architectures through
language tasks: BERT (encoder-only), GPT-2 (decoder-only), and FLAN-T5
(encoder-decoder).

Objectives
-   Load pretrained models using Hugging Face Transformers.
-   Compare how the models handle a missing-word task.
-   Compare sentence continuation and summarization behavior.
-   Observe how model architecture and training objectives affect task
    suitability.

Libraries and models
-   Transformers-pipelines, tokenizers, model loading, and generation.
-   SentencePiece -tokenizer support used by FLAN-T5.
-   BERT (bert-base-uncased`)- used with a fill-mask pipeline.
-   GPT-2 (gpt2)- used for text generation.
-   FLAN-T5 (google/flan-t5-smal`)- used for instruction-following text-to-text generation.

Workflow and tasks
1.  Install transformers and sentencepiece.
2.  Load BERT, GPT-2, and FLAN-T5.
3.  Task A --- Fill in the missing word: BERT ranks candidates for a
    [MASK] token; GPT-2 continues from a left-to-right prompt; FLAN-T5
    responds to an instruction asking it to fill the blank.
4.  Task B --- Continue the sentence: GPT-2 and FLAN-T5 continue a
    sentence. The notebook notes that standard BERT is not designed for
    open-ended generation.
5.  Task C --- Summarization: GPT-2 is prompted to summarize a
    paragraph, and FLAN-T5 receives a summarization instruction. The
    notebook notes that standard BERT is not a text-summarization
    generator.
6.  Print the outputs and mark the experiment complete.

Expected output
The notebook prints BERT's top five fill-mask candidates and scores,
GPT-2's generated continuations, and FLAN-T5's responses for the three
tasks. Exact text outputs may vary by model version and generation
settings.

