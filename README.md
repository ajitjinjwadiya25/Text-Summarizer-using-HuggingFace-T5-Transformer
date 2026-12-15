# Text-Summarizer-using-HuggingFace-Transformer

This project focuses on building a Transformer-based abstractive text summarization application using the pre-trained **T5-Small model** and the **SAMSum dialogue summarization dataset**.

The model was fine-tuned to generate concise and meaningful summaries from conversational text. A web-based application was also developed using FastAPI and HTML/CSS to provide an interface for generating summaries.

## what I did 

1) Dialogue Data Preprocessing: Performed data cleaning, text normalization, removal of unwanted tags, and preparation of input-output text sequences.
2) Tokenization: Applied subword tokenization using the T5 tokenizer, with padding and truncation to handle variable-length dialogue sequences.
3) Model Fine-tuning: Fine-tuned the pre-trained T5-Small encoder-decoder architecture for dialogue-based abstractive summarization using PyTorch and Hugging Face Transformers.
4) Training Configuration: Configured training parameters, including learning rate, batch size, number of epochs, maximum input/output sequence lengths, and beam search decoding.
5) Model Saving and Inference: Saved and loaded the fine-tuned model and tokenizer for generating summaries.
6) Web Application Development: Integrated the trained model with a FastAPI backend and HTML/CSS frontend to build a web-based summarization application.

