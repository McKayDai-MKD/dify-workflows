# dify-workflows

A set of [Dify](https://dify.ai) workflows for long-form content production: article
generation, polishing, image prompting, and a research brief.

Written for Chinese publishing (微信公众号), so the workflow names and the prompts inside them
are in Chinese. If you produce English content, the structure still applies — you'll be
rewriting the prompts.

Pairs with [dify-strapi-tools](https://github.com/McKayDai-MKD/dify-strapi-tools), which writes the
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
| `mckay/hshine-tech` | Writes the result into Strapi — see [dify-strapi-tools](https://github.com/McKayDai-MKD/dify-strapi-tools) |

**If you don't have `hshine-tech` installed**, Dify will flag the missing dependency on import.
That's fine: the workflow still opens, you just delete or replace the tool nodes at the end and
copy the output out manually.

## Import

Dify → **Studio** → **Import DSL** → pick a `.yml`.

Then open the workflow and fill in:

- **Model** — the DSL references SiliconFlow models by name; swap for whatever provider you use
- **Environment variables** — `strapi_url` and `strapi_token`, if you keep the write-back nodes

## 配合使用的另外两个仓库

写一篇文章、存进 CMS，完整链路涉及三个仓库。每个都能单独用，合起来是一条流水线：

| 仓库 | 作用 | 运行在 |
|---|---|---|
| **dify-workflows**（本仓库） | Dify 工作流：文章生成、润色、配图、调研简报 | Dify |
| [dify-strapi-tools](https://github.com/McKayDai-MKD/dify-strapi-tools) | Dify 工具插件，把工作流的产出写回 CMS | Dify |
| [strapi-ai-assistant](https://github.com/McKayDai-MKD/strapi-ai-assistant) | Strapi 后台里的按钮，把当前条目发给 Dify 工作流处理 | Strapi |

搭建顺序：

1. **Strapi**：按 dify-strapi-tools 的说明建好 `article-generated`、`text-to-image` 两个内容类型，并生成 API 令牌。
2. **Dify**：安装 dify-strapi-tools 插件，导入本仓库的 DSL，在环境变量里填 `strapi_url` 和 `strapi_token`。
3. **Strapi 后台按钮（可选）**：按 strapi-ai-assistant 的说明，把插件复制到 `src/plugins/mckay-ai`，构建后建一条 `workflow-config` 指向要用的工作流。

两点要知道：

- **这三个仓库不是针对同一个 Strapi 版本写的。** dify-strapi-tools 当时配合的是 Strapi 4.x，strapi-ai-assistant 要求 Strapi 5.x。两边都用到 `api::article-generated.article-generated` 这个内容类型，但 dify-strapi-tools 没有在 Strapi 5 上验证过。
- **按钮和工作流靠配置关联，不靠文件名。** strapi-ai-assistant 在 `workflow-config` 里记的是 Dify 的流程 ID，指向哪个 DSL 文件由你决定，没有哪个按钮写死对应本仓库的某个文件。

## How these are built

Nothing exotic. Each workflow is a straight line of LLM nodes with JSON-schema-constrained
output, so the next node can parse the previous one's result without guessing. Where the output
feeds a tool call, the schema is enforced by the prompt and re-validated in the tool.

The interesting part is not the graph — it's the prompts, which took longer to settle than the
code did. They're in the YAML, readable as-is.

## License

MIT.
