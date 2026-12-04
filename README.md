# Agentic AI: FAISS RAG and Spotify tool calling

Two example notebooks that give Google Gemini tools to use.

| Notebook | What it shows |
|---|---|
| `main_rag.ipynb` | A LangChain agent with three tools: search over local PDFs (FAISS), a calculator and DuckDuckGo web search |
| `main_spotify.ipynb` | Gemini function calling with a Python function that queries the Spotify Web API |

## Setup

Tested to install on Python 3.12.

```bash
pip install -r requirements.txt
cp .env.example .env    # then fill in your keys
jupyter notebook
```

| Variable | Needed for |
|---|---|
| `GOOGLE_API_KEY` | Both notebooks ([Google AI Studio](https://aistudio.google.com/)) |
| `CLIENT_ID`, `CLIENT_SECRET` | The Spotify notebook ([Spotify developer dashboard](https://developer.spotify.com/dashboard)) |
| `GEMINI_MODEL` | Optional. Overrides the model in both notebooks |

`.env` is git-ignored. Never commit real keys.

The default models are `gemini-3.8-flash` (RAG) and `gemini-3.5-flash-lite` (Spotify), the [listed replacements](https://ai.google.dev/gemini-api/docs/deprecations) for the 2.5 models retired on 1 December 2026.

## RAG agent

1. Loads the PDF, text and Markdown files in `docs/` and splits them into chunks of 1,200 characters (150 overlap).
2. Embeds them with `all-MiniLM-L6-v2` into a FAISS index in `faiss_index/`.
3. Builds a conversational ReAct agent with memory and the three tools.
4. Runs example questions.

The sample documents are three arXiv papers: [Attention Is All You Need](https://arxiv.org/abs/1706.03762), [LoRA](https://arxiv.org/abs/2106.09685) and [DeepSeek-R1](https://arxiv.org/abs/2501.12948).

The index is built on the first run and then reused. After changing `docs/`, set `REBUILD_INDEX = True`. Loading an index unpickles a file, so only load one you built yourself.

## Spotify tool

`get_top_tracks` finds the artist, preferring an exact name match, then asks for their top tracks.

Spotify [removed the top-tracks endpoint for Development Mode apps](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide) in 2026. When it is unavailable, the function returns up to 10 tracks from a search instead. **Those are not a popularity ranking**, and the model is told to say so. Development Mode also has account requirements; see the same guide.

## Limitations

- These are demonstrations, not production code.
- `initialize_agent` and `ConversationBufferMemory` are deprecated LangChain APIs, so `langchain` is pinned below 1.0.
- Free Gemini quotas can be hit quickly, as an agent makes several calls per question.
- Web search results can be irrelevant. Check answers against their sources.
