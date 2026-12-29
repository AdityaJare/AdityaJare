<a href="https://adityajare.github.io/"><img width="100%" src="./assets/horizon.svg" alt="Aditya Jare · AI Engineer"></a>

<p align="center">
  <a href="https://adityajare.github.io/"><strong>Portfolio</strong></a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/aditya-jare-73b071218/"><strong>LinkedIn</strong></a> &nbsp; · &nbsp;
  <a href="https://huggingface.co/adityajare/intent-detection-distilbert"><strong>Hugging Face</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/AdityaJare?tab=repositories"><strong>Repositories</strong></a>
</p>

I’m **Aditya**, an AI engineer working with language, speech and computer vision. I like building tools that let people check what the model understood, whether that’s a clause in a contract or a number spoken across a shop counter.

## Three things you can try

<img align="right" width="22%" alt="Two linked contract clauses" src="./assets/clauses.svg">

### [JURY AI](https://github.com/RajendraMargale22/JURI-AI/tree/feature/jury-workspace-contract-review) · Read two clauses together

A company can move an employee to another region. Two sections later, refusing the move counts as resignation. I built the retrieval chatbot and worked on the contract reviewer for this team project. The reviewer points back to both clauses so you can check the connection.

[Read the sample offer](https://github.com/RajendraMargale22/JURI-AI/blob/feature/jury-workspace-contract-review/contract-review-samples/benchmark-214c/02-Brass.txt) &nbsp;·&nbsp; [See what the reviewer missed](https://github.com/RajendraMargale22/JURI-AI/blob/feature/jury-workspace-contract-review/contract-review-samples/benchmark-214c/README.md)

<br clear="right">

<img align="right" width="22%" alt="A voice waveform" src="./assets/speech.svg">

### [Bol Khata · बोल खाता](https://github.com/AdityaJare/bolkhata) · Keep a ledger by voice

Say **“Ramesh Patil ne 200 udhar liye”** and the ledger adds ₹200 to his balance. If two customers share a first name, it asks which one you meant. Shopkeepers can record sales, expenses and credit in Hindi, Marathi or Hinglish.

[Try the voice commands](https://github.com/AdityaJare/bolkhata#what-to-say) &nbsp;·&nbsp; [Explore ambiguous inputs](https://github.com/AdityaJare/bolkhata#how-it-handles-bad-input)

<br clear="right">

<img align="right" width="22%" alt="An earnings chart with one data point highlighted" src="./assets/finance.svg">

### [FinPulse](https://github.com/AdityaJare/FinPulse) · Check an earnings claim

What changed in a company’s guidance between quarters? FinPulse searches earnings calls and filings, then shows the original passages alongside the answer so you can compare the wording and figures.

[Explore the retrieval pipeline](https://github.com/AdityaJare/FinPulse) &nbsp;·&nbsp; [Open the app](https://finpulseai.streamlit.app/)

<br clear="right">

## Model experiments

**[ResNet-18 from scratch](https://github.com/AdityaJare/resnet-from-scratch/blob/main/resnet.ipynb)** &nbsp; `PyTorch` &nbsp; `CIFAR-10`<br>
I implemented the residual blocks and trained the network on a laptop GPU with 4 GB of VRAM. My run reached **91.8% test accuracy in 15 epochs**.

**[Intent detection](https://github.com/AdityaJare/Intent-Detection-llm-)** &nbsp; `DistilBERT` &nbsp; `Transformers`<br>
I fine-tuned a classifier to map short requests to actions. You can [download the model and tokenizer](https://huggingface.co/adityajare/intent-detection-distilbert) and try your own phrasing.

<details>
<summary><strong>How I test a contract reviewer</strong></summary>

I start with two versions of the same offer. In one, a company replaces defective equipment. In the other, the employee pays for the replacement even when the defect was already there.

I check whether the reviewer highlights the right section, then check whether it leaves the protective version alone. On one [ten-document pilot](https://github.com/RajendraMargale22/JURI-AI/blob/feature/jury-workspace-contract-review/contract-review-samples/benchmark-214c/README.md), the combined system found 11 of 13 target sections but raised a false alarm in all three protective documents. That’s why I track false alarms alongside missed risks.

</details>

---

**What I work with** &nbsp; Python · PyTorch · scikit-learn · FastAPI · Pinecone · ChromaDB · TypeScript · React
