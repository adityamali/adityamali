# Aditya Mali

I build developer tools and machine learning systems that run locally. I like working close to the details, whether that means tracing how Git stores a directory or figuring out how small a search model can get and still return useful results.

[LinkedIn](https://www.linkedin.com/in/adityamali2003/) · [Email](mailto:adityamali2003@gmail.com)

## [OpenDistil](https://github.com/adityamali/OpenDistil) · Local model distillation

What should a search box suggest when someone types `lnod` instead of `lond`?

In OpenDistil’s offline search demo, a model ranks place names using signals like swapped letters and overlapping character pairs. The [training recipe](https://github.com/adityamali/OpenDistil/blob/main/recipes/search_kd.toml) trains a larger model, teaches a smaller one to reproduce its rankings, and exports the smaller model to ONNX for CPU inference.

[Run the place-name demo](https://github.com/adityamali/OpenDistil/blob/main/docs/SEARCH.md) · [Explore the Python SDK and CLI](https://github.com/adityamali/OpenDistil#readme)

## Developer tools

| Project | How it works |
| --- | --- |
| **[GitLine](https://github.com/adityamali/GitLine)** · Rust | A terminal interface for Git and GitHub. A [Tokio worker](https://github.com/adityamali/GitLine/blob/main/src/jobs/mod.rs) takes jobs from a bounded queue and broadcasts results back to the interface. |
| **[GitPy](https://github.com/adityamali/GitPy)** · Python | I built a small version control system to understand Git internals. Its [tree writer](https://github.com/adityamali/GitPy/blob/main/modules/base.py#L14-L30) walks directories recursively and stores files as blobs and directories as trees. |

## Open source

- **Penguin Mail** · I [set up the Rust library](https://github.com/Penguin-Mail/mail-core/pull/1) and [added an SMTP experiment](https://github.com/Penguin-Mail/mail-core/pull/2). Both pull requests merged.
- **JupyterLab** · I [proposed a fallback](https://github.com/jupyterlab/jupyterlab/pull/16770) for editors where the language supports line comments only. The proposal closed without merging.

If you try OpenDistil and a search result looks wrong, [open an issue](https://github.com/adityamali/OpenDistil/issues) with the query, the result you expected, and what came back.
