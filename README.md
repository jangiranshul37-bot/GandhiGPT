# GandhiGPT

A character-level Transformer trained on writings by Mahatma Gandhi. GandhiGPT is an educational experiment in language modeling—not a factual chatbot or a representation of Gandhi’s views.

🌐 **[Try the live demo](https://prashantjangir-git-hub.github.io/GandhiGPT/)** · **[View the repository](https://github.com/prashantjangir-git-hub/GandhiGPT)**

## About the Project

GandhiGPT learns patterns from a text dataset of Gandhi’s writings and generates text one character at a time. The project explores how a small decoder-only Transformer can learn language patterns from a large text corpus.

Generated text is AI-generated and should not be treated as authentic quotations or statements by Mahatma Gandhi.

## Model Specifications

| Parameter | Value |
|---|---|
| Architecture | Decoder-only Transformer |
| Tokenization | Character-level |
| Vocabulary size | 205 |
| Embedding dimension | 64 |
| Attention heads | 4 |
| Transformer layers | 4 |
| Context length | 32 characters |
| Training iterations | 5,000 |
| Approximate parameters | 228K |
| Framework | PyTorch |

Reported training loss: **1.5976**  
Reported validation loss: **1.5955**

**Pretrained checkpoint:** [`checkpoints/gandhi_gpt_checkpoint.pth`](checkpoints/gandhi_gpt_checkpoint.pth)

## Dataset

The training data is derived from the [Gandhi Dataset](https://github.com/AbelTheGeorge/Gandhi-Dataset) by AbelTheGeorge.

The prepared text contains approximately 79.4 million characters across 90,915 lines. The cleaned dataset is not included in this repository.

Please refer to the original dataset source for its licensing and usage terms.

## Project Structure

```text
GandhiGPT/
├── checkpoints/
│   ├── README.md
│   └── gandhi_gpt_checkpoint.pth
├── data/
│   └── README.md
├── .gitignore
├── LICENSE
├── README.md
├── app.py
├── favicon.svg
├── gandhi_generate.py
├── gandhi_gpt.ipynb
├── index.html
├── requirements.txt
├── script.js
└── style.css
```

## Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/prashantjangir-git-hub/GandhiGPT.git
cd GandhiGPT
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the API

```bash
python app.py
```

This starts the backend only. It serves a JSON API (not the website) at `http://localhost:10000` by default. To use a different port, set the `PORT` environment variable (e.g. `PORT=5000 python app.py`).

To check that the model loaded, open `http://localhost:10000/health` in your browser. It should show `"model_loaded": true`.

### 4. Serve the frontend

In a **second terminal**, from the project folder, run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser. Use port `8000`, because the API only allows requests from `http://localhost:8000` and `http://127.0.0.1:8000` (see the CORS list in `app.py`).

### 5. Connect the frontend to your local API

By default, `script.js` sends requests to the hosted Render API. To use your local server instead, change `API_URL` at the top of `script.js`:

```js
const API_URL = 'http://localhost:10000';
```

If you started the API on another port, use that port here. Reload the page and click **Generate** to test it. Please don't commit this change; switch `API_URL` back to the hosted URL before opening a pull request.

## Contributing

Contributions are welcome! You can help improve the project by:

- Reporting bugs or suggesting features through GitHub Issues.
- Improving the interface, accessibility, or user experience.
- Improving model inference, documentation, or code quality.
- Testing the application and submitting focused pull requests.

For larger changes, please open an issue first to discuss the proposed improvement.

## Limitations

- The model is small and experimental; generated text may be repetitive, incoherent, or inaccurate.
- It does not verify facts or understand historical context.
- Generated text is not attributable to Mahatma Gandhi.
- The model and demo are intended for educational and research exploration.

## Acknowledgements

- [AbelTheGeorge/Gandhi-Dataset](https://github.com/AbelTheGeorge/Gandhi-Dataset) for the source dataset.
- The PyTorch team and open-source community for the tools and resources that made this project possible.

## License

The original source code and documentation are licensed under the MIT License. See [`LICENSE`](LICENSE) for details.

The dataset, trained checkpoint, and other third-party materials may be subject to separate terms. Please check their respective licenses before reuse.

---

Made as a learning project exploring language modeling with a small Transformer.
