This notebook demonstrates how Transformer models assign attention to
tokens in an input sentence. It loads pretrained BERT and GPT-2 models,
extracts attention weights from the final Transformer layer, and
displays those weights as heatmaps.

The activity helps compare bidirectional attention in BERT with causal,
left-to-right attention in GPT-2

-   Understand tokenization and Transformer attention.
-   Load pretrained BERT and GPT-2 models using Hugging Face
    Transformers.
-   Extract attention weights from a selected layer and attention head.
-   Visualize the weights and compare the models' attention pattern
-   Transformer: loading pretrained tokenizers and models.
-   Matplotlib: plotting.
-  Seaborn: creating attention heatmaps.

## How the notebook works

1.  Install the required libraries.
2.  Load the bert-base-uncased and gpt2 pretrained models and their
    tokenizers.
3.  Ask the user for a sentence.
4.  Tokenize the sentence and run each model with attention output
    enabled.
5.  Print the tokens and attention tensor shapes.
6.  Plot one heatmap for BERT and one for GPT-2.

In each heatmap, rows are query tokens (the tokens doing the attending)
and columns are key tokens (the tokens being attended to). The cell
values are post-softmax attention weights.

Expected output

The notebook prints the token lists and attention tensor shapes for BERT
and GPT-2, then displays two heatmaps. GPT-2's causal attention mask
prevents a token from attending to future tokens; BERT's attention is
bidirectional. Attention patterns vary by layer, head, and input
sentence.

