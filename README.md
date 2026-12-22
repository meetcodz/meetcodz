<div align="center">

<img src="https://raw.githubusercontent.com/meetcodz/meetcodz/main/assets/header.svg?v=3" width="100%" alt="Meet Modi" />

<br/>

<a href="https://github.com/meetcodz">
  <img src="https://img.shields.io/badge/GitHub-0d1117?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="GitHub" />
</a>
<a href="https://www.linkedin.com/in/meet-modi-a80a69385/">
  <img src="https://img.shields.io/badge/LinkedIn-0d1117?style=flat-square&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn" />
</a>
<img src="https://komarev.com/ghpvc/?username=meetcodz&color=58a6ff&style=flat-square&label=VIEWS" alt="Profile Views" />

</div>

---

## Open Source Contributions

### Merged Pull Requests (10)

| Repository | PR | Area | Summary |
| :--- | :--- | :--- | :--- |
| `kubeflow/pipelines` | [#16483](https://github.com/kubeflow/pipelines/pull/16483) | Backend | Propagated HTTP `r.Context()` in `PipelineUploadServer.canUploadVersionedPipeline` into `IsAuthorized`. |
| `kubeflow/pipelines` | [#16482](https://github.com/kubeflow/pipelines/pull/16482) | Backend | Reused auth-fetched SQL rows across `getPipeline`, `getPipelineVersion`, `getJob`, and `getRunWithHydration` (`hydrateTasks=false` in `canAccessRun`). |
| `kubeflow/pipelines` | [#15912](https://github.com/kubeflow/pipelines/pull/15912) | Backend | Propagated request `context.Context` through `fetchTemplateFromPipelineVersion` and object-store reads to support cancellation and deadlines. |
| `kubeflow/pipelines` | [#15780](https://github.com/kubeflow/pipelines/pull/15780) | Backend | Eliminated duplicate database reads in `ExperimentServer` by reusing the experiment model fetched during authorization. |
| `kubeflow/pipelines` | [#15777](https://github.com/kubeflow/pipelines/pull/15777) | Backend | Eliminated N+1 database queries in `ArtifactServer` task-artifact authorization using batched `GetArtifactsByIDs` lookups. |
| `kubeflow/pipelines` | [#15615](https://github.com/kubeflow/pipelines/pull/15615) | Backend / Docs | Documented service error-rate Prometheus metrics and cleaned up resolved TODOs. |
| `kubeflow/pipelines` | [#15507](https://github.com/kubeflow/pipelines/pull/15507) | Backend | Added missing `sql.Rows.Err()` checks after row iteration in storage and `client_manager`. |
| `kubeflow/pipelines` | [#15506](https://github.com/kubeflow/pipelines/pull/15506) | Backend | Preserved non-wrapper JSON container log lines in the archive log reader. |
| `kubeflow/trainer` | [#4453](https://github.com/kubeflow/trainer/pull/4453) | Controller | Rejected reserved `KUBEFLOW_TRAINER_OPT_` environment variables in `OptimizationJob.spec.trainJobTemplate` admission validation. |
| `kubeflow/mcp-server` | [#642](https://github.com/kubeflow/mcp-server/pull/642) | Tests | Added explicit `pytest.param(..., id=...)` for the 100k payload in `log_stream_test.py` to fix Windows `PYTEST_CURRENT_TEST` overflow. |

### Active Pull Requests (In Review)

| Repository | PR | Area | Summary |
| :--- | :--- | :--- | :--- |
| `kubeflow/pipelines` | [#16361](https://github.com/kubeflow/pipelines/pull/16361) | Backend / CRD | *(Approved)* Track controller-observed reconciliation state (`ObservedGeneration`, `/status` subresource, `Reconciliation`, online column migration, snapshot `LEFT JOIN`) for recurring runs. |
| `kubeflow/pipelines` | [#16527](https://github.com/kubeflow/pipelines/pull/16527) | Backend | Fail closed on empty namespaces and run IDs in `ListArtifactTasks` multi-user authorization. |
| `kubeflow/pipelines` | [#16529](https://github.com/kubeflow/pipelines/pull/16529) | Frontend Server | Set explicit `Content-Type` (`application/json` / `text/plain`) and guard `decodeURIComponent` in `pod-info.ts` and `tensorboard.ts`. |
| `kubeflow/trainer` | [#4737](https://github.com/kubeflow/trainer/pull/4737) | Runtime | Surface `newRuntimeInfo` errors in `ValidateObjects` and nil-guard `TemplateSpecApply` and `JobSet.Validate`. |
| `kubeflow/trainer` | [#4644](https://github.com/kubeflow/trainer/pull/4644) | Initializer | Strip trailing slashes and reject empty path segments in Kaggle dataset and model URIs. |
| `kubeflow/mcp-server` | [#641](https://github.com/kubeflow/mcp-server/pull/641) | Core / Tests | *(LGTM)* Add deterministic thread-safety and exception-filtering tests for `CircuitBreaker`, `RateLimiter`, and `@retry_with_backoff`. |
| `openeverest/openeverest` | [#3994](https://github.com/openeverest/openeverest/pull/3994) | CLI | Propagate `context.Context`, 30s HTTP timeout, and 1 MiB response size cap when fetching remote plugin manifests. |

---

## Selected Projects

* **[Maestro](https://github.com/meetcodz/maestro)** — Local-first AI browser assistant backed by a Go orchestration service, Chrome Manifest V3 extension, and local LLM execution.
* **[Xavi](https://github.com/meetcodz/Xavi)** — Real-time AI meeting assistant with an invisible glass overlay, live transcription, and context-aware talking points.
* **[Spatiotemporal Graph-of-Graphs (ST-GoG)](https://github.com/meetcodz/spatiotemporal-graph-of-graphs)** — PyTorch implementation of the ST-GoG framework for Multivariate Time Series Classification with dilated ResTCN, multi-scale GCN, and explainability heatmaps.
* **[Fake News Detection System](https://github.com/meetcodz/fake-news-detection-system)** *(1st Place, DEVKRITI '26)* — Modular NLP text-classification pipeline with confidence scoring and evidence retrieval.

---

## Technical Stack

<div align="center">

| Domain | Technologies |
| :--- | :--- |
| **Languages** | <img src="https://skillicons.dev/icons?i=go,python,cpp,c,ts,js" alt="Languages" height="32" /> |
| **Cloud & Systems** | <img src="https://skillicons.dev/icons?i=kubernetes,docker,linux,bash,git,github" alt="Cloud and Systems" height="32" /> |
| **ML & Data** | <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,scikitlearn,pandas,numpy" alt="ML and Data" height="32" /> |
| **Databases & Web** | <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,fastapi,tailwind" alt="Databases and Web" height="32" /> |

</div>

---

## Activity & Analytics

<div align="center">

<img height="175" src="https://github-readme-stats.vercel.app/api?username=meetcodz&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=7AA2F7&text_color=C0CAF5&icon_color=7AA2F7" alt="GitHub Stats" />
<img height="175" src="https://streak-stats.demolab.com/?user=meetcodz&theme=tokyonight&hide_border=true&background=0D1117&ring=7AA2F7&fire=FF9E64&currStreakLabel=7AA2F7" alt="GitHub Streak" />
<br/>
<img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=meetcodz&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=7AA2F7&text_color=C0CAF5" alt="Top Languages" />

</div>

<br/>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/meetcodz/meetcodz/main/dist/pet.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/meetcodz/meetcodz/main/dist/pet-light.svg">
  <img alt="YourTomo Companion" src="https://raw.githubusercontent.com/meetcodz/meetcodz/main/dist/pet.svg" width="100%">
</picture>

<br/><br/>

<a href="https://github.com/egorthinks/git-bonsai">
  <img src="https://raw.githubusercontent.com/meetcodz/meetcodz/main/output/bonsai-growth.gif" width="320" alt="Git Bonsai" />
</a>

</div>
