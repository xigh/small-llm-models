# Small chat models (0 to 4B) on Hugging Face

> [!NOTE]
> Gemma 4 E2B is kept as an exception: 5.12B parameters in total, above the 5.0B limit, but 2.3B effective. It is the reference model of our benchmarks. Gemma 4 E4B (8.0B in total) is left out.

These catalogs go with [Herbert](https://github.com/xigh/herbert-jit-q4), the inference engine written by Philippe Anel, and with his web site [philippe-anel.fr](https://philippe-anel.fr), where the article series "RAG sur petites machines" (RAG on small machines) uses them. They list the small open chat models published on Hugging Face, text only or text with images, to choose the chat model of a RAG pipeline that runs on a machine with 8 GB of RAM and no GPU.

## What is here

| File | Content |
| --- | --- |
| [`CATALOG.md`](CATALOG.md) | The main table: models from the main publishers, without quantized copies, base, instruct and reasoning variants only. Readable directly on github.com. |
| [`catalog/`](catalog/) | The other repositories (fine-tunes and copies from other accounts, quantized versions, specialised or intermediate variants), split by size so that each file stays readable on github.com. |
| [`docs/index.html`](docs/index.html) | The same data in one page that sorts and filters. |
| `data/` | The Hugging Face survey of 23 November 2026, and the active sizes read in model cards. |
| `tools/` | The generator, which writes the Markdown and the HTML from `data/`. |

### Why an HTML page next to the Markdown

The Markdown is the catalog: it reads on github.com without anything else. The HTML page adds what a Markdown table can't do: sort by any column with a click on its header, combine filters (main publishers, quantized versions, variants, recognized by Herbert, measured by us, mixture of experts, open source, size) and search by name, publisher, architecture or license. GitHub shows the source of an HTML file, not the page: download it and open it in a browser, it needs no server and no network.

### GitHub Pages

This repository is private, and GitHub Pages isn't enabled on it. GitHub serves Pages from a private repository only on paid plans; the day the repository becomes public, Pages can serve the page as it is: Settings, Pages, deploy from the branch `main` and the folder `/docs`. The page is `docs/index.html`, self-contained, so nothing has to move.

## Which models

The rule (decision of 6 December 2026) is on the **total** size, the parameters stored in the repository, which is what has to fit in memory:

- a model is in when its total is **4.0B or less**;
- a model announced as 4B is in up to **5.0B** in total, because the vision tower and the embedding tables come on top of the announced 4B. "Announced as 4B" means a plain `4B` in the name (not `A4B` nor `E4B`), or, in the model card, a base model whose name says `4B` (a fine-tune of Qwen3-4B);
- every other model above 4.0B is out, mixtures of experts included, whatever their active size: Qwen3-30B-A3B, Qwen3.5-35B-A3B, gemma-4-26B-A4B and gpt-oss-20b are out;
- a model whose total is unknown is out. The survey gives the total of every repository with safetensors weights, and a repository without them isn't listed.

Models of the main table in by the 4B margin: Qwen/Qwen3-4B, Qwen/Qwen3-4B-Base, Qwen/Qwen3-4B-Instruct-2507 and Qwen/Qwen3-4B-Thinking-2507 (4.02B), tencent/Hunyuan-4B-Instruct (4.22B), BAAI/Bunny-v1_0-4B (4.26B), BAAI/Bunny-v1_1-4B (4.27B), google/gemma-3-4b-it and google/gemma-3-4b-pt (4.30B), zai-org/glm-edge-4b-chat (4.33B), Qwen/Qwen3-VL-4B-Instruct and Qwen/Qwen3-VL-4B-Thinking (4.44B), nvidia/Nemotron-H-4B-Base-8K and nvidia/Nemotron-H-4B-Instruct-128K (4.49B), nvidia/Llama-3.1-Minitron-4B-Width-Base and nvidia/Llama-3.1-Nemotron-Nano-4B-v1.1 (4.51B), inclusionAI/SingVL_S1_4B, Qwen/Qwen-Drive-1.0-4B and tencent/WePocketModel1.0-4B (4.54B), Qwen/Qwen3.5-4B and Qwen/Qwen3.5-4B-Base (4.66B), tencent/WeVisOne-VL-4B (4.83B). 143 more are in [`catalog/3B-to-5B.md`](catalog/3B-to-5B.md). They are marked "4B margin" in the Total column.

Exception: Gemma 4 E2B (5.12B total, 2.3B effective) is kept because it is the reference model of our benchmarks. See the note at the top. Only `google/gemma-4-E2B-it` is kept, marked in the Total column; the base model `google/gemma-4-E2B` is out. Gemma 4 E4B, `google/gemma-4-E4B-it` and `google/gemma-4-E4B` (8.0B in total, 4.5B effective), is out like every other model above 5.0B.

The two sizes, total and effective or active, always appear side by side: the total decides, the effective or active size tells the compute per token.

## Columns

- **Total**: the parameters stored in the repository, from its safetensors metadata, vision tower and embedding tables included. This is what has to fit in memory. Rule: a total of 4.0B or less, or 5.0B or less for a model announced as 4B (see "Which models"). "4B margin" marks a model in between 4.0B and 5.0B by that margin; "above the 5.0B limit, kept as an exception" marks Gemma 4 E2B, the one exception (see the note at the top).
- **Effective / active**: the parameters used to compute one token.
  - Dense model: the same as the total.
  - Mixture of experts (MoE): the active parameters, shared layers plus the experts picked for each token.
  - Gemma E2B and E4B: the effective parameters, without the per-layer embedding tables, which are looked up and don't take part in the matrix products.
  - "unknown" when no source gives it. The value is never estimated.
- **Source of the active size**:
  - `config.json: no experts`: the configuration declares no experts, so the model is dense. The survey data carries `model_type` and the expert counts of `config.json`, not the layer sizes, so an active size is never computed from it.
  - `config.json of base model` or `of derived repos`: the repository has no configuration in the survey data, and its architecture comes from its base model or from the repositories derived from it.
  - `model card`: a value read in the model card. The mixtures of experts were checked by hand on 13 October 2026, Gemma 4 E2B and E4B on 25 November 2026 (`data/model-card-sizes.json`).
  - `model name`: the size announced by the name (A400M, A800M, E2B). It is rounded: an A800M model has about 800M active parameters.
  - `base model ...`: a quantized copy or a fine-tune takes the value of the model it declares as its base.
  - `unknown`: a mixture of experts without any of these, or a repository without configuration.
- **Architecture**: `model_type` from `config.json`.
- **Herbert**: see below.
- **License**, with "(open)" for an open source license (see Filters). **Downloads** over 30 days and **creation date**, from the API.

In the main table, 7 rows out of 293 have an unknown effective or active size; 357 out of 1,629 in all.

## Herbert support

The Herbert column says whether the public Herbert code recognizes the architecture of the model when it loads it, and whether we measured the model ourselves:

- **recognized**: the `model_type` is one the loader accepts. For a text and image model, the vision tower must be read too; "text part only" says the text model is read but not the vision tower. A restriction is given in brackets: "x86-64 only" when the kernels of the model are emitted for x86-64 only (AArch64 and RISC-V refuse it), "output not yet compared with transformers" for the architectures added after 0.1.0 whose output hasn't been checked yet.
- **measured**: the model ran in our own benchmarks for the article series: LFM3-1.7B, Qwen3.5-2B, Qwen3.5-0.8B, Qwen3-1.7B, Gemma 4 E2B (instruct) and SmolLM3-3B.
- **no**: the architecture isn't in the public code. **unknown**: no `model_type` in the survey data.

Checked on 6 December 2026 in the public repositories: [herbert-jit-q4](https://github.com/xigh/herbert-jit-q4), branch [`multi-modeles`](https://github.com/xigh/herbert-jit-q4/tree/multi-modeles) at commit `86410a8` of 3 December 2026 (`src/core/config.rs` and `src/engine/vision*.rs`; the branch `main` is still the release 0.1.0, commit `64024f2` of 15 November 2026, which doesn't read `llama`, `apertus` nor `nemotron`), and [herbert-rs](https://github.com/xigh/herbert-rs) at `44c9a83` (`crates/core/src/config.rs`). The other public `herbert-*` repositories read Qwen3.5 only (herbert-jit-bf16, herbert-metal-bf16, herbert-vk-bf16, herbert-vk-f16, herbert-cuda-bf16, herbert-cuda-f16), a single model of its own (herbert-olala), or hold benchmarks without a model loader (the four `*-bench` repositories).

- Text: `qwen2`, `qwen3`, `qwen3_moe`, `qwen3_vl`, `qwen3_vl_moe`, `qwen3_5`, `qwen3_5_moe`, `smollm3`, `gemma4`, `gemma4_unified`, `ministral3`, `mistral3`, `mistral`, `mixtral`, `granite`, `granitemoe`, `granitemoehybrid`, `lfm2`, `lfm2_moe`, `lfm3`, `lfm3_vl` (and their `_text` forms), and since 0.1.0 `llama`, `apertus` and `nemotron`.
- Vision: Gemma 4, Qwen3.5 and Qwen3.5 MoE, Qwen3-VL and Qwen3-VL MoE, LFM3-VL, Mistral 3 (Pixtral). On Gemma 4 E2B and E4B, the branch `multi-modeles` reads the image tokens causally, as transformers does, and takes an image budget of 70 to 1120 tokens (`--image-tokens`, or `image_max_tokens` in the request).

The three architectures added after 0.1.0 come with restrictions the column states. Apertus and Nemotron (Luciole) need the xIELU, squared ReLU and `LayerNorm1P` kernels, emitted for x86-64 only. Llama is read only with a plain RoPE, without attention or MLP biases: Llama 3.1 to 3.3 declare a scaled RoPE (`rope_type` `llama3`), which the loader refuses. The survey data doesn't carry `rope_scaling`, so this is told by the name, not read from each configuration: the models whose name or base model says Llama 3.1, 3.2 or 3.3 are marked "no (Llama 3 scaled RoPE, told by the name)", and another `llama` model with a scaled RoPE would still be marked recognized and refused at load. For all three, the Herbert README says the output isn't yet compared with transformers. OVHcloud's Olala (`olala`) is read too, by `herbert-jit-chat` only; at 7B in total it is outside this catalog.

Recognized means the loader accepts the architecture, not that this particular model was validated. Gemma 3 and LFM2-VL aren't in the public code.

## Known gaps

- The survey is a snapshot of 23 November 2026. A model published later isn't here: MiniCPM5-15B-A2.5B, a mixture of experts with 2.5B active parameters released on 3 December 2026 and measured in our benchmarks, is missing for that reason.
- The survey covers the complete model list of 52 publishers, plus the first 1,000 models by downloads and by trending score for each pipeline tag. A model from another publisher outside these lists is missing.
- The survey wasn't filtered on the total size: the generator applies the rule above to it, and leaves out 2,933 repositories of the chat pipeline tags, mixtures of experts of 30B and more among them.

## How the survey was made

The public Hugging Face API was queried on 23 November 2026, in two passes:

- the first 1,000 models by downloads, then by trending score, for the pipeline tags `text-generation`, `image-text-to-text`, `feature-extraction`, `sentence-similarity` and `text-ranking` (files `data/hf-2026-11-23/raw-*.json`);
- the complete model list of 52 publishers (Qwen, Google, Meta, Hugging Face, LiquidAI, IBM, Microsoft, Allen AI, Mistral, NVIDIA, BAAI, Jina and others; files `data/hf-2026-11-23/org-*.json`).

The script that ran these queries isn't included; the files are the API responses. An id found in several files is merged: one copy often carries `config` when another doesn't.

What is kept: pipeline tag `text-generation` ("text"), or `image-text-to-text` and `any-to-any` ("text + image"), a safetensors parameter count, and the size rule above. Training checkpoints (names with "step", "checkpoint", "stage", "ckpt", "intermediate") are dropped.

## Filters of the HTML page

- Main publishers only (on by default): hides the fine-tunes and copies from other accounts.
- Without quantized versions (on by default): hides GGUF, AWQ, GPTQ, FP8, MLX, ONNX and similar repositories, by name or by the `base_model:quantized:` tag.
- Base, instruct and reasoning only (on by default): hides speculative decoding drafts, specialised models (code, math, OCR, audio, translation, medical, guards, reward models), intermediate training stages, adapters, merges, and fine-tunes of another publisher's model. This is a heuristic on the name and the declared base model; untick it to see everything.
- Recognized by Herbert, measured in our benchmarks, mixture of experts or effective size only.
- Open source only: licenses approved by the OSI, public domain, and open licenses without use restrictions (CC BY, CC BY-SA, OpenMDW, CDLA permissive, ODC-BY). Excluded: NC and ND licenses, RAIL and OpenRAIL, the Llama, Gemma and LFM licenses, and missing or unknown licenses. This is the license declared on Hugging Face, not a legal reading.
- Effective or active size, and free text search.

## Regenerating

```sh
sh tools/regenerate.sh
```

This runs `MODE=llm python3 tools/gen.py`, which rebuilds `CATALOG.md`, `catalog/*.md` and `docs/index.html` from `data/`, offline, with Python 3 and its standard library only. The page template is `tools/template.html`. The files in `data/hf-2026-11-23/` are trimmed copies of the API responses: only the entries with a chat pipeline tag and a safetensors parameter count are kept, since the generator drops every other entry (`tools/trim_data.py` did the trimming). All 52 `org-*.json` files are kept, even when empty, because the generator counts them.

## Tests

No benchmark of the chat models is published in this repository yet. The six models we measured are marked "measured" in the Herbert column; their benchmarks, with method and raw results, will come in [`benchmarks/`](benchmarks/).

## Benchmarks

The benchmarks run on these models, with their results, go in [`benchmarks/`](benchmarks/).
