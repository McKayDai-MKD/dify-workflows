# dify-workflows

A set of [Dify](https://dify.ai) workflows for long-form content production: article
generation, polishing, image prompting, and a research brief.

Written for Chinese publishing (微信公众号), so the workflow names and the prompts inside them
are in Chinese. If you produce English content, the structure still applies — you'll be
rewriting the prompts.

Pairs with [dify-strapi-tools](https://github.com/McKayDai/dify-strapi-tools), which writes the
result back into Strapi.

---

## What's inside

| File | What it does |
|---|---|
| `微信公众号文章生成器.yml` | The full pipeline. Outline → section-by-section drafting → image prompts → write into the CMS. The largest and most developed of the set. |
| `微信公众号文章生成器-生成n篇.yml` | Batch variant: takes a topic list and produces N articles in one run. |
| `微信公众号文章润色.yml` | Polishing pass over an existing draft: tone, structure, redundancy, and a list of claims that need a source. |
| `微信公众号文章配图.yml` | Image-only workflow: reads an article, derives prompts, generates the images, attaches them. |
| `创业指南.yml` | Long-form research brief — the "explain this domain properly" workflow, less templated than the article ones. |

The two article generators share the same skeleton; the batch one is the single-article graph
driven by a loop.

## Dependencies

Two plugins, both declared in the DSL:

| Plugin | Why |
|---|---|
| `langgenius/siliconflow` | Model provider (marketplace plugin) |
| `mckay/hshine-tech` | Writes the result into Strapi — see [dify-strapi-tools](https://github.com/McKayDai/dify-strapi-tools) |

**If you don't have `hshine-tech` installed**, Dify will flag the missing dependency on import.
That's fine: the workflow still opens, you just delete or replace the tool nodes at the end and
copy the output out manually.

## Import

Dify → **Studio** → **Import DSL** → pick a `.yml`.

Then open the workflow and fill in:

- **Model** — the DSL references SiliconFlow models by name; swap for whatever provider you use
- **Environment variables** — `strapi_url` and `strapi_token`, if you keep the write-back nodes

## How these are built

Nothing exotic. Each workflow is a straight line of LLM nodes with JSON-schema-constrained
output, so the next node can parse the previous one's result without guessing. Where the output
feeds a tool call, the schema is enforced by the prompt and re-validated in the tool.

The interesting part is not the graph — it's the prompts, which took longer to settle than the
code did. They're in the YAML, readable as-is.

## License

MIT.
