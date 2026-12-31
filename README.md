# Smart Document Assistant

Upload a PDF, Word or PowerPoint file and ask questions about it. The assistant finds the parts of the file that matter and answers from them.

We built it as FineTuners, a team of five, at the **MINeD Hackathon 2024**. The task was a chatbot for scientific documents.

![Your file is read, cut into chunks and stored in FAISS. When you ask a question, the 4 closest chunks are found and Mistral 7B writes an answer from them.](docs/how-it-works.svg)

## How it works

This way of working is called RAG (retrieval-augmented generation). A language model has never seen your file, so the assistant looks up the right parts first and hands them to the model together with your question.

1. **Upload a file.** The file ending decides which reader is used.
2. **Take out the text.** For PDFs, references in square brackets such as `[12]` are removed.
3. **Cut it into chunks** of about 512 characters. Neighbouring chunks overlap a little, so fewer sentences get lost at a cut.
4. **Store the chunks by meaning.** Each chunk becomes a list of numbers, called an embedding. Texts that mean similar things get similar numbers.
5. **Ask a question.** FAISS finds the 4 chunks closest to it.
6. **Get an answer.** Mistral 7B is told to use only those chunks.

## Built with

| Job | Tool |
|---|---|
| Reading files | PyPDF2, python-docx, python-pptx |
| Chunks and the steps between them | LangChain |
| Embeddings | `all-mpnet-base-v2` from Sentence Transformers |
| Search | FAISS |
| Answers | Mistral 7B Instruct, made smaller (4-bit) so it fits on a free Colab GPU |
| Upload and chat screens | Gradio |

## Try it

You need a Google account. Everything runs on Google Colab, for free and without an API key.

1. **[Open the notebook in Colab](https://colab.research.google.com/github/Aarshit-33/Smart-Document-Assistant/blob/main/FineTuners_Code.ipynb)**.
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Run the cells from top to bottom. At the **File Uploader**, upload your file and click **Submit** before you go on.
4. The next cell downloads Mistral 7B (about 15 GB, from Hugging Face to Colab, not to your PC). This takes some minutes.
5. Ask your questions in the chat at the end.

**Colab opens the upload and chat screens through a public link.** Anyone who has the link can use them while your session runs, so don't use secret documents, and end the session when you are done.

The notebook was written in early 2024 and updated in December 2026 for today's libraries. The versions it installs are fixed, and it was tested on a Colab T4 GPU.

## What is in this repo

- [FineTuners_Code.ipynb](FineTuners_Code.ipynb): all the code
- [FineTuners_Presentation.pdf](FineTuners_Presentation.pdf): the slides we showed, with the team
- [FineTuners_documentation.pdf](FineTuners_documentation.pdf): the short description we handed in at the hackathon

## Limits

- One file at a time. For another file, upload it and run the two cells after the uploader again.
- Scanned pages don't work, because they are pictures and not text.
- Tables in Word files are skipped.
- Chat messages are answered one by one. It does not remember earlier questions.
- The answer does not show which part of the file it came from, and it can be wrong.

I later built on the same idea in [AI Quizzer](https://github.com/Aarshit-33/AI-Quizzer), which turns notes into quizzes, shows the matching part of your notes, and is [live](https://ai-quizzer-teal.vercel.app).
