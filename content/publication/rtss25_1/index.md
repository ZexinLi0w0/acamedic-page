---
title: "LeMix: Unified Scheduling for LLM Training and Inference on Multi-GPU Systems"

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
- Yufei Li
- Zexin Li
- Yinglun Zhu
- Cong Liu

# Author notes (optional)
# author_notes:
# - "Equal contribution"
# - "Equal contribution"

date: "2025-07-20T00:00:00Z"
doi: "https://arxiv.org/pdf/2507.21276"

# Schedule page publish date (NOT publication's date).
publishDate: "2024-07-20T00:00:00Z"

# Publication type.
# Legend: 0 = Uncategorized; 1 = Conference paper; 2 = Journal article;
# 3 = Preprint / Working Paper; 4 = Report; 5 = Book; 6 = Book section;
# 7 = Thesis; 8 = Patent
publication_types: ["1"]

# Publication name and optional abbreviated publication name.
publication: "In *46th IEEE Real-Time Systems Symposium* 🌟 Outstanding Paper Award"
publication_short: "In *RTSS'25* 🌟 Outstanding Paper Award"

abstract: >-
  LLM inference requests arrive unevenly, and different stages of pipeline-parallel training can
  leave GPUs idle. LeMix schedules inference and training together across multiple GPUs to make
  use of this idle capacity while meeting inference response-time targets. It profiles the
  workloads offline, predicts how they will interfere when they share resources, and adjusts
  scheduling decisions at runtime. Compared with running training and inference separately,
  LeMix achieved up to 3.53 times the throughput and up to 2.12 times the rate of meeting
  response-time targets in the evaluated workloads.
  
# Summary. An optional shortened abstract.
summary:

tags: [deep learning, system]

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: 'https://arxiv.org/pdf/2507.21276'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.

# image:
#   caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/pLCdAaMFLTE)'
#   focal_point: ""
#   preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.

# projects:
# - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.

# slides: example
---
<!--
{{% callout note %}}
Click the *Cite* button above to demo the feature to enable visitors to import publication metadata into their reference management software.
{{% /callout %}}

{{% callout note %}}
Create your slides in Markdown - click the *Slides* button to check out the example.
{{% /callout %}}

Supplementary notes can be added here, including [code, math, and images](https://wowchemy.com/docs/writing-markdown-latex/). -->
