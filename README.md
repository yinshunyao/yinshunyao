- 👋 Hi, I'm **Shunyao Yin** (@yinshunyao)
- 🏢 Company site: **[hipp.site](http://hipp.site/)** · WeChat: **17302868369**

## About Me

AI product engineer with hands-on experience in **local AI agent / operation-avatar systems**, **Python full-stack development**, **model evaluation & collaborative review**, and **end-to-end industrial / agricultural CV delivery** (data prep → train → deploy → serve).  
I focus on turning complex AI workflows into stable, usable products with clear architecture and efficient delivery — from **observe → plan → act loops on your own machine** to **config-driven multi-model inference** for field devices and production lines.

## Core Technical Strengths

- **Local agent platforms**: LLM planning with tool calling, capability registries, hard safety gates (path / lease / anti–fake-success), checkpoints, plan graphs, and PWA session shells
- **Python engineering**: Django / FastAPI / Flask / gRPC, API design, service orchestration, and automation tooling
- **AI application integration**: LLM integration (Qwen / OpenAI-compatible), agent execution flow design, mid-run reflect & post-hoc task review
- **Model evaluation & review**: push detect/classify results, detailed box/class edits or quick whole-image review, recompute metrics from human ground truth; collaborative review also covers annotation-style correction
- **CV/ML engineering**: PyTorch / OpenCV / NumPy; YOLO detect·segment·cls, RT-DETR / RF-DETR, ConvNeXt / timm, ArcFace; VOC/YOLO/COCO data pipelines and hard-case augmentation
- **CV inference & deployment**: config-driven multi-root pipelines; **YOLO / ONNX Runtime / TensorRT** backends; per-class confidence & diagonal-size (`dia`) filters; relative-size rerank; Gradio + FastAPI / HTTP serving; encrypted customer-side train packages
- **Delivery & maintainability**: modular architecture, environment bootstrap scripts, reproducible local deployment, and operation-friendly design

## Project Highlights

### 1) fawai-avatar — Local Operation Avatar (PC / Phone)

Not a chat-only bot. **fawai-avatar** is a long-running assistant on your machine: understand the goal → observe the environment → plan the next step → run tools / files / shell (and desktop input when available) → verify again. You talk from a LAN PWA (or optional tunnel); the work stays **local**.

Open project: **[yinshunyao/fawai-avatar](https://github.com/yinshunyao/fawai-avatar)** · Site: [hipp.site/fawai/](http://hipp.site/fawai/)

![fawai-avatar session list](./fawai-avatar-session.png)

![fawai-avatar in-chat step stream](./fawai-avatar-steps.png)

![fawai-avatar plan graph](./fawai-avatar-plan.png)

**What it does today**

- **Brain / Control / Observe**: planner never touches devices; control hard-runs tools with path & foreground-lease gates; observe feeds screen / AX / filesystem / tool digests back into planning
- **Cross-device session**: local HTTP/WS gateway + phone/desktop PWA; in-chat step stream, live thinking, resume-from-step, voice ASR, zh/en UI
- **Coding & files (background)**: precise patch, multi-file writes, code index / grep, Git, session Diff, version snapshots, Python session tools (`py_write` / `py_pip` / `py_run`)
- **Complex-task plan mode**: orchestrator emits a digraph → supervisor nodes → executor steps; failed-node retry keeps completed work; explicit full replan only
- **Memory & self-evolution**: personal lore (FTS), Skill library, script “shovels”; task review → checklist → backup then patch Skill / lesson / code / rules
- **Platforms**: macOS desktop (coding + optional GUI); Linux headless (gateway + coding/files/shell); optional Playwright browser tools

**Boundary (honest)**  
Phone PWA is a **session client**, not on-device phone control. Arbitrary-App / Electron GUI grounding is still deepening; background coding and file loops are the strongest path today.

**Internal eval (v0.1.3)** — weighted score **79.5 / B** (see repo `doc/版本/`)

### 2) Insect Pest Recognition — Train-to-Serve CV Platform

End-to-end pest identification for **sticky-trap field devices, lab evaluation, and production APIs** — covering data augmentation, multi-framework training, config-driven inference, and online delivery.

Open inference reference: **[yinshunyao/script](https://github.com/yinshunyao/script)**

![Insect Pest Recognition](./害虫识别项目.png)

**Training & data**

- Built a field-oriented train suite: detect-for-localize → classify-for-species (avoids near-species collisions on one detect head)
- Covered rare / stacked / occluded insects via transparent-bug augmentation, background paste, and per-class sampling quotas
- Unified VOC/YOLO multi-source merge; YOLO / RetinaNet / RT-DETR detection and YOLO-cls / ConvNeXt / DINOv3 / ArcFace classification entries

**Inference & filtering (JSON-configurable)**

- **Multi-backend detect**: Ultralytics YOLO (`.pt`), TensorRT (`.engine`), ONNX Runtime (`.onnx`) on the same `PredictSize` pipeline; YOLO segment + nested YOLO-cls / timm ConvNeXt
- **Config-driven routing**: recursive `out` → `models.cls` decision tree (class / regex / diagonal-size interval keys); lab / field / custom profiles via `run_model` without code changes
- **Confidence & size gates**: root + per-class `detect_conf` / `cls_conf`, large/small body-size floors, pixel or mm diagonal (`dia` / `dia_mm`), and **same-image relative-size rerank** when top-1 scale mismatches peers
- **Geometry & morphology**: same-class IoU merge, big/small IoR nesting filters, `mask_rate`, dark-ratio, sticky-trap ROI, multi-scale sliding windows, in-big small-insect recovery
- **Explainable rejects**: `filter_reason` on dropped instances (threshold / cls / dia / relative_size / geometry / …)

**Serving & quality loop**

- Gradio test UI + FastAPI REST (`/insect_3_predict`), health checks, warmup, hot profile switching, TensorRT / batch / multi-process pools for GPU throughput
- Built-in Pascal VOC validation, incremental batch resume, hard-case export, and offline det/cls threshold grid search

**Beijing competition stack (`det-v2.0.5` + `cls-3.12.2`)**

| Scene | Metric | Result |
|:---|:---|---:|
| Staged (`baipai`) | Corrected official score | **86.50%** |
| Staged | Instance accuracy (TP/FN/FP) | 89.08% (914 / 41 / 71) |
| Field (`shengchan`, 67 imgs) | Score with ID=0 false reports | **64.71%** |
| Field | Score ID≥3 only | **78.09%** |
| Field | Instance accuracy | 91.48% (1385 / 23 / 63) |

### 3) Scanly — Furniture Edge-Banding Defect Detection

Line-scan / panel CV for **furniture edge-banding defects** on production boards: locate → classify → board-level NG / label / discharge decisions across three cameras (top / side / bottom).

Open project: **[yinshunyao/scanly](https://github.com/yinshunyao/scanly)**

**Scope**

- **Detection backends**: YOLO, detect-core (RT-DETRv2), detect-mark, OBB
- **Taxonomy**: core defects (e.g. GlueSeam / Tackless / GlueGap / GlueResidue / BandBroken …), shielded non-defects (ResidualTape / Hole / Zigzag / Label), scheme-gated rares
- **Edge serving**: HTTP + Gradio with area thresholds and per-class enable flags; customer machines can run **pyfernet-encrypted** train packages (no plaintext `.py` on disk)

**Current delivery pick (v3.3.1, RT-DETRv2 r34, 3 classes: GlueSeam / Tackless / GlueGap)**

| Metric | Value |
|:---|---:|
| val mAP50-95 / mAP50 | **0.391** / 0.783 |
| test mAP50-95 | **0.356** |
| test box F1 (conf 0.5) | 0.777 |
| Images with ≥1 hit (has GT) | **212 / 234** |
| Online latency (CUDA ORT, warmed) | ≈ **33–38 ms**/image |

### 4) hipp-metric — Model Evaluation & Collaborative Review

Platform product for **pushing detection / classification results**, human review (edit boxes & classes, or quick whole-image pass), then **recomputing algorithm metrics from human ground truth**. Collaborative review also covers annotation-style correction — so evaluation and review stay in one place.

Open project: **[yinshunyao/hipp-metric](https://github.com/yinshunyao/hipp-metric)** · Live: [hipp.site/metric/](http://hipp.site/metric/)

![hipp-metric projects](./hipp-metric-projects.jpg)

- **Ingest**: projects with detect / classify / detect+cls; push samples via API (`image_url` or upload + `objects[]`)
- **Review**: detailed edit or quick review; per-sample status and stats; read-only share links
- **Metrics**: after review, recompute detection / classification metrics and confusion from human labels
- **Identity**: shared login with the hipp platform (product code `metric`); site path `/metric/`

### 5) hipp-or — Intelligent Requirements Analysis

Product **hipp-or** (“clarify the requirement before talking implementation”): multi-client LLM requirements consulting with wallet billing, wired to **Dify** (keys stay server-side) plus shared identity/wallet via **hipp-manager** (product code `or`).

Open project: **[yinshunyao/hipp-or](https://github.com/yinshunyao/hipp-or)** · Live: [hipp.site/or/](http://hipp.site/or/)

![hipp-or login](./hipp-or-login.png)

![hipp-or requirements session](./hipp-or-session.png)

- **Stack**: FastAPI (`hipp-api`) + Vue user web (`hipp-web`) + Vue admin (`hipp-admin`) + uni-app mini program (`hipp-uni`)
- **Chat**: WebSocket streaming to Dify Chat (SSE/HTTP fallback); multimodal attachments; archive / share read-only links; stable business `code` + `message` (e.g. balance insufficient)
- **Monetization**: SMS/password login with SSO to `/mgr/`; wallet recharge & session deduct; ecommerce short-link one-shot cards (`/a/{token}`)
- **Ops**: same-site subpath deploy (`/or/`, `/or/manager/`, `/or/api/`); agent configs in admin (`vadmin_agent`) without shipping Dify secrets to clients

## Platform (hipp.site)

Company site for **成都智臻善算科技有限公司**: [hipp.site](http://hipp.site/) · source [yinshunyao/hipp-main](https://github.com/yinshunyao/hipp-main)

| Path | Product |
|:---|:---|
| [/fawai/](http://hipp.site/fawai/) | fawai-avatar (open-source local avatar; promo page) |
| [/cv/](http://hipp.site/cv/) | Visual asset shelf (datasets / models / inference APIs) |
| [/metric/](http://hipp.site/metric/) | Model evaluation & collaborative review |
| [/or/](http://hipp.site/or/) | Requirements analysis |
| [/vf/](http://hipp.site/vf/) | VoiceFix cloud dubbing |
| [/cert/](http://hipp.site/cert/) | HTTPS certificate ops |

## Open Repositories

| Repo | Description |
|:---|:---|
| [yinshunyao/fawai-avatar](https://github.com/yinshunyao/fawai-avatar) | Local PC/phone operation avatar (observe → plan → act; PWA session) |
| [yinshunyao/script](https://github.com/yinshunyao/script) | Insect pest config-driven multi-root inference (Gradio + REST) |
| [yinshunyao/scanly](https://github.com/yinshunyao/scanly) | Furniture edge-banding defect train / eval / edge serve |
| [yinshunyao/hipp-metric](https://github.com/yinshunyao/hipp-metric) | Model evaluation & human review (metrics from ground truth) |
| [yinshunyao/hipp-or](https://github.com/yinshunyao/hipp-or) | Intelligent requirements analysis (Web / admin / mini program) |
| [yinshunyao/hipp-main](https://github.com/yinshunyao/hipp-main) | Company site (`hipp.site`) landing pages |
| [yinshunyao/yinshunyao](https://github.com/yinshunyao/yinshunyao) | This GitHub profile README |

## Collaboration Focus

- Open to collaborations on **local AI agents / operation avatars**, **AI products**, **LLM conversational apps**, **Web backend systems**, **model evaluation / review loops**, **agricultural / industrial CV**, and **CV inference / MLOps delivery**
- Strong preference for projects that require both **engineering depth** and **product delivery speed**

<!---
yinshunyao/yinshunyao is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
