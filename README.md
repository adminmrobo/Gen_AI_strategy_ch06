**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 생성형 AI 활용 전략 — AI 연구실 해설

강의 **「생성형 AI 활용 전략」** 교안을 장마다 하나의 인터랙티브 해설 페이지로 옮긴 시리즈입니다.
박사 · 조수(하루) · 초파리 연구원 · 주판봇 네 캐릭터가 진행하고, 실험과 대결, 확인 퀴즈로 내용을 직접 확인합니다.

글 · 안상선 ((주)M-Robo 대표) · Ahn Sangsun

![표지](og_06.webp)

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 페이지 목록

| 장 | 페이지 | 다루는 내용 |
|---|---|---|
| 제6장 | [프롬프트로 창업하기 — 카페와 쇼핑몰에 일을 맡기는 8요소 프레임워크](06_prompt_startup.html) | 8요소 프레임워크(R·T·P·A·S·K·F·C), SMART 목표, 세그먼트와 체류 시간, 예산 제약, 고급 기법(자기일관성·샘플링 투표·REACT·RAG·생각트리) |
| 제5장 | [프롬프트로 창업 장부 미리 써 보기 — 카페·패션몰 업종분석](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 이전 장 (다른 저장소) |

전체 목차는 [`index.html`](index.html)에서 볼 수 있습니다.

### 제6장 페이지 구성

- **사다리 다섯 칸:** ① 한 줄 질문(프롬프트 조립기) → ② 역할·목표(SMART 판정기) → ③ 정책·대상·말투·지식(세그먼트 바꿔 끼우기) → ④ 형식·제약(예산 제약 실험) → ⑤ 고급 기법(네이밍 가중치 채점 · 가격 세 접근 통합 · REACT 세 바퀴)
- **대결:** 카페 창업 계획을 한 줄 프롬프트(초파리 연구원)로 쓸까, 8요소 프롬프트(주판봇)로 쓸까. 판정 기준은 말하지 않은 요구 조건 8개의 적중률 (시드 고정 100회)
- **확인 퀴즈:** 12문항 (계산 문항 3개)
- **지식 색인·꾸러미:** 개념 83개 · 관계 129개. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS를 ZIP 하나로 내려받기

> 실험은 모두 **설명용 모형**이며 실제 AI를 부르지 않습니다. 네이밍 점수(예제 6-18), 가격 추천가(예제 6-17), 세그먼트 체류 시간(예제 6-03)은 교안의 예시값이고, 나머지 숫자는 설명용으로 정한 값입니다. 창업 판단의 근거로 쓰지 마세요.

## 폴더 구조

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

해설 페이지는 **파일 하나로 완결**됩니다. 그림과 캐릭터, 지식 그래프 데이터가 모두 HTML 안에 들어 있어 내려받아 더블클릭만 해도 열립니다. 인터넷이 없으면 웹 글꼴만 시스템 글꼴로 바뀝니다.

## GitHub Pages로 공개하기

1. 이 폴더의 내용을 저장소 맨 위(root)에 올립니다.
2. 저장소 **Settings → Pages**에서 *Source*를 `Deploy from a branch`, 브랜치를 `main`, 폴더를 `/ (root)`로 정합니다.
3. 잠시 뒤 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`에서 목차가 열립니다.

### 공개 뒤 한 번 바꿀 것

SNS 공유 미리보기가 그림을 가져가려면 `og:image`가 전체 주소여야 합니다.

| 파일 | 지금 | 바꿀 값 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 같은 줄 | 같은 주소 |

목차의 제5장 카드는 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`를 가리킵니다. 5장 저장소의 Pages가 켜져 있어야 썸네일과 링크가 열립니다.

꾸러미의 개념 ID는 지금 `urn:lab:` 접두어를 씁니다. 공개 주소가 정해지면 바꿀 수 있습니다(`docs/KG_00_registry.json` 참조). 6장에서 새로 등록한 ID는 70개이고, `lab:concept/prompt-engineering`은 5장과 함께 씁니다.

## 새 장 추가하기

1. `NN_slug.html` 이름으로 해설 페이지를 올립니다 (예: `07_xxx.html`).
2. `thumb_NN.webp`(600×400)와 `og_NN.webp`(1200×630)를 함께 올립니다.
3. `index.html`의 목차에 카드 하나를 복사해 넣고 링크·제목·썸네일을 바꿉니다. 장 번호는 목차 카드에만 적습니다.
4. 이 README의 **페이지 목록** 표에 한 줄 추가합니다.
5. `docs/`에 그 장의 명세서·지시문을 넣고, `KG_00_registry.json`에 새 개념 ID를 합칩니다.

## 출처와 인용

- 원자료: 「제6장 프롬프트 엔지니어링 활용 — 창업 프로세스 실습: 카페·패션 쇼핑몰」 강의용 교안
- 인용 예: 안상선 (2026). 프롬프트로 창업하기 — 카페와 쇼핑몰에 일을 맡기는 8요소 프레임워크. AI 연구실 해설 대시보드 · 생성형 AI 활용 전략, v1.0.
- 고급 기법의 문헌: ReAct (Yao 외, ICLR 2023), Self-Consistency (Wang 외, ICLR 2023), RAG (Lewis 외, NeurIPS 2020), Tree of Thoughts (Yao 외, NeurIPS 2023), Least-to-Most (Zhou 외, ICLR 2023), Reflexion (Shinn 외, 2023). DOI·쪽수는 확인 전입니다.
- BibTeX·RIS는 페이지 맨 아래 **온톨로지·서지 꾸러미**에서 복사할 수 있습니다.

## 크레딧

- 캐릭터: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (캐릭터 팩 v1.1 @ `107ce63`, 주판봇 포함)
- 제작 도구: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 스킬
- 표지 그림: 지금은 캐릭터 팩 그림으로 만든 임시 표지입니다. 주판봇이 나오는 새 표지는 `docs/COVER_06_prompt_startup.md` 지시문으로 생성할 예정입니다
- 글꼴: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## 라이선스

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
아직 정하지 않았습니다. 정해지기 전까지 모든 권리는 저자에게 있습니다. 네 캐릭터의 권리는 캐릭터 저장소의 안내를 따릅니다.

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.

---

<a id="en"></a>

# Generative AI strategy — AI Lab Explainer

A series that turns the lecture material **"Generative AI Strategy"** into one interactive explainer page per chapter.
Four characters — the Doctor, the Assistant (Haru), the Fruit Fly Researcher and AbaBot — guide you, and you check the content directly through experiments, a showdown, and a quiz.

Text · Ahn Sangsun (CEO, M-Robo Inc.) · Ahn Sangsun

![Cover](og_06.webp)

## Language

This series is available in the original Korean and six translations.

- To choose: use the 🌐 language selector at the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto-switch: on your first visit to a Korean page, if your browser language is a supported one, you are moved to that language version. Opening a translated address opens it as is.
- Append something like `?lang=en` to the address to open it directly in that language.
- Language files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Page list

| Chapter | Page | Content covered |
|---|---|---|
| Chapter 6 | [Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls](06_prompt_startup.en.html) | The 8-element framework (R·T·P·A·S·K·F·C), SMART goals, segments and dwell time, budget constraints, advanced techniques (self-consistency, sampling vote, ReAct, RAG, tree of thoughts) |
| Chapter 5 | [Writing a startup ledger ahead of time with prompts — cafe and fashion mall industry analysis](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Previous chapter (other repo) |

The full table of contents is at [`index.html`](index.en.html).

### Chapter 6 page structure

- **Five-rung ladder:** ① One-line question (prompt assembler) → ② Role and goal (SMART judge) → ③ Policy, audience, tone, knowledge (swap segments) → ④ Format and constraints (budget constraint experiment) → ⑤ Advanced techniques (naming weight scoring · three pricing approaches combined · three rounds of ReAct)
- **Showdown:** Write the café business plan as a one-line prompt (Fruit Fly Researcher), or as an 8-element prompt (AbaBot)? Judged by how well each hits 8 unstated requirements (100 runs, fixed seed)
- **Check quiz:** 12 questions (3 calculation questions)
- **Knowledge index and package:** 83 concepts · 129 relations. Download JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS as one ZIP

> All experiments are **explanatory models** and do not call a real AI. The naming score (example 6-18), the price recommendation (example 6-17), and segment dwell time (example 6-03) are example values from the lecture material; the other numbers are values chosen for explanation. Do not use them as a basis for startup decisions.

## Folder structure

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Each explainer page is **self-contained in one file**. The illustrations, characters, and knowledge-graph data are all inside the HTML, so downloading it and double-clicking is enough to open it. Without internet, only the web fonts switch to system fonts.

## Publishing with GitHub Pages

1. Put the contents of this folder at the root of the repository.
2. In the repository **Settings → Pages**, set *Source* to `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. After a short while, the table of contents opens at `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### One change after publishing

For the SNS share preview to pick up the image, `og:image` must be a full address.

| Files | Now | Value to change |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Same line | Same address |

The chapter 5 card in the table of contents points to `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages for the chapter 5 repo must be enabled for the thumbnail and link to open.

Concept IDs in the package currently use the `urn:lab:` prefix. Once the public address is decided, they can be changed (see `docs/KG_00_registry.json`). The new IDs registered in chapter 6 number 70, and `lab:concept/prompt-engineering` is used together with chapter 5.

## Adding a new chapter

1. Upload the explainer page with the name `NN_slug.html` (e.g., `07_xxx.html`).
2. Upload `thumb_NN.webp` (600×400) and `og_NN.webp` (1200×630) together.
3. Copy one card into the table of contents in `index.html` and change the link, title, and thumbnail. The chapter number is written only on the table of contents card.
4. Add one line to the **Page list** table in this README.
5. Put that chapter's specification and instructions in `docs/`, and merge the new concept IDs into `KG_00_registry.json`.

## Sources and citation

- Source: lecture material "Chapter 6 Applying prompt engineering — startup process practice: cafe and fashion shopping mall"
- Citation example: Ahn Sangsun (2026). Starting a business with prompts — an 8-element framework for handing work to cafes and shopping malls. AI Lab Explainer Dashboard · Generative AI Strategy, v1.0.
- Literature for advanced techniques: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOIs and page numbers are not yet verified.
- BibTeX and RIS can be copied from the **Ontology & bibliography package** at the bottom of the page.

## Credits

- Characters: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (character pack v1.1 @ `107ce63`, including AbaBot)
- Production tool: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer skill
- Cover art: for now, a temporary cover made from character pack illustrations. A new cover featuring AbaBot is planned to be generated from the instructions in `docs/COVER_06_prompt_startup.md`
- Font: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## License

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Not yet decided. Until it is, all rights belong to the author. The rights to the four characters follow the guidance in the character repository.

---

<a id="zh"></a>

# 生成式 AI 应用策略 — AI 实验室解说

这是将讲义 **《生成式 AI 应用策略》** 教案按章改编而成的交互式解说页面系列。
由博士、助手（Haru）、果蝇研究员、算盘宝四个角色主持，通过实验、对决和测验直接确认内容。

撰文 · 安尚善（M-Robo 公司 CEO）· Ahn Sangsun

![封面](og_06.webp)

## 语言

本系列提供韩文原版及 6 种外语版本。

- 选择方法：在页面顶部菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次访问韩文页面时，如果浏览器语言受支持，会自动切换到对应语言版本。直接通过译文地址访问则原样打开。
- 在地址末尾加上 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## 页面列表

| 章 | 页面 | 涵盖内容 |
|---|---|---|
| 第 6 章 | [以提示词创业 — 把工作交给咖啡店与商城的八要素框架](06_prompt_startup.zh.html) | 八要素框架（R·T·P·A·S·K·F·C）、SMART 目标、细分人群与停留时间、预算约束、高级技术（自洽性、采样投票、REACT、RAG、思维树） |
| 第 5 章 | [用提示词预先编写创业账本 — 咖啡店·服装商城行业分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 上一章（其他仓库） |

完整目录请见 [`index.html`](index.zh.html)。

### 第 6 章页面结构

- **五级阶梯：** ① 一句话提问（提示词组装器）→ ② 角色与目标（SMART 判定器）→ ③ 政策·对象·语气·知识（细分替换）→ ④ 格式·约束（预算约束实验）→ ⑤ 高级技术（命名权重评分 · 三种定价方法整合 · REACT 三轮）
- **对决：** 把咖啡店创业计划写成一句话提示词（果蝇研究员），还是写成8要素提示词（算盘宝）。判定标准是未明说的8项要求的命中率（固定种子，100次）
- **确认测验：** 12 题（其中计算题 3 题）
- **知识索引·数据包：** 概念 83 个 · 关系 129 条。可将 JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS 打包为一个 ZIP 下载。

> 所有实验均为**说明用模型**，不会调用真实 AI。命名评分（示例 6-18）、定价建议价（示例 6-17）、细分停留时间（示例 6-03）为教案中的示例值，其余数字为说明用设定值。请勿作为创业决策的依据。

## 文件夹结构

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解说页面为**单文件完整呈现**。图片、角色与知识图谱数据均内嵌于 HTML 中，下载后双击即可打开。离线时仅网络字体会切换为系统字体。

## 通过 GitHub Pages 公开

1. 将此文件夹内容上传到仓库根目录（root）。
2. 在仓库 **Settings → Pages** 中，将 *Source* 设为 `Deploy from a branch`，分支选 `main`，文件夹选 `/ (root)`。
3. 稍后即可在 `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` 打开目录。

### 公开后需修改一次的内容

要让社交媒体分享预览能抓取图片，`og:image` 必须使用完整地址。

| 文件 | 当前 | 需改为 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 所在行 | 同一地址 |

目录中第 5 章卡片指向 `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`。需先开启第 5 章仓库的 Pages，缩略图与链接才能打开。

数据包中的概念 ID 目前使用 `urn:lab:` 前缀。公开地址确定后可以更改（参见 `docs/KG_00_registry.json`）。第 6 章新注册的 ID 共 70 个，`lab:concept/prompt-engineering` 与第 5 章共用。

## 添加新章节

1. 以 `NN_slug.html` 命名上传解说页面（例：`07_xxx.html`）。
2. 同时上传 `thumb_NN.webp`（600×400）与 `og_NN.webp`（1200×630）。
3. 在 `index.html` 目录中复制一张卡片并粘贴，然后更改链接、标题与缩略图。章节编号只写在目录卡片中。
4. 在本 README 的**页面列表**表格中添加一行。
5. 将该章的说明书与指令放入 `docs/`，并将新的概念 ID 合并到 `KG_00_registry.json` 中。

## 出处与引用

- 原始资料：《第 6 章 提示工程应用 — 创业流程实践：咖啡店·服装商城》讲义教案
- 引用示例：安尚善（2026）。以提示词创业 — 把工作交给咖啡店与商城的八要素框架。AI 实验室解说仪表板 · 生成式 AI 应用策略，v1.0。
- 高级技术文献：ReAct（Yao 等，ICLR 2023）、Self-Consistency（Wang 等，ICLR 2023）、RAG（Lewis 等，NeurIPS 2020）、Tree of Thoughts（Yao 等，NeurIPS 2023）、Least-to-Most（Zhou 等，ICLR 2023）、Reflexion（Shinn 等，2023）。DOI 与页码待确认。
- BibTeX·RIS 可在页面底部的**本体·文献包**中复制。

## 致谢

- 角色：[adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（角色包 v1.1 @ `107ce63`，含算盘宝）
- 制作工具：[adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer 技能
- 封面图：目前为使用角色包绘图制作的临时封面。含算盘宝的新封面将通过 `docs/COVER_06_prompt_startup.md` 指令生成
- 字体：IBM Plex Sans KR（Google Fonts，SIL Open Font License）

## 许可

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
尚未确定。在确定前，所有权利归作者所有。四个角色的权利遵循角色仓库的说明。

---

<a id="ja"></a>

# 生成AI活用戦略 — AI研究室 解説

講義 **「生成AI活用戦略」** の教案を章ごとに一つのインタラクティブ解説ページに移したシリーズです。
博士 · 助手（ハル） · ショウジョウバエ研究員 · アバボットの四人のキャラクターが進行し、実験と対決、確認クイズで内容を直接確かめます。

執筆 · 安尚善（株式会社M-Robo 代表） · Ahn Sangsun

![表紙](og_06.webp)

## 言語

このシリーズは韓国語の原本と外国語版6つで見られます。

- 選び方: 画面最上部のメニューの 🌐 言語選択ボックスや、右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版に移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## ページ一覧

| 章 | ページ | 扱う内容 |
|---|---|---|
| 第6章 | [プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク](06_prompt_startup.ja.html) | 8要素フレームワーク(R·T·P·A·S·K·F·C)、SMART目標、セグメントと滞在時間、予算制約、高度な技法（自己整合性・サンプリング投票・REACT・RAG・思考の木） |
| 第5章 | [プロンプトで起業の帳簿を先に書いてみる — カフェ·ファッションモール業種分析](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | 前の章（別リポジトリ） |

目次全体は [`index.html`](index.ja.html) で見られます。

### 第6章のページ構成

- **はしご五段:** ① 一行の質問（プロンプト組立機） → ② 役割・目標（SMART判定機） → ③ 方針・対象・口調・知識（セグメントの差し替え） → ④ 形式・制約（予算制約実験） → ⑤ 高度な技法（命名の重み付け採点 · 価格三アプローチ統合 · REACT三巡）
- **対決:** カフェの起業計画を一行プロンプト（ショウジョウバエ研究員）で書くか、八要素プロンプト（アバボット）で書くか。判定基準は言われていない要求条件8つの的中率（シード固定100回）
- **確認クイズ:** 12問（計算問題3つ）
- **知識索引·パッケージ:** 概念83個 · 関係129個。JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS を ZIP 一つでダウンロード

> 実験はすべて **説明用のモデル** で、実際のAIは呼び出しません。命名スコア（例題6-18）、価格の推奨価格（例題6-17）、セグメントの滞在時間（例題6-03）は教案の例示値で、残りの数字は説明用に決めた値です。起業判断の根拠には使わないでください。

## フォルダ構成

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

解説ページは **ファイル一つで完結** します。図とキャラクター、知識グラフのデータがすべて HTML の中に入っているので、ダウンロードしてダブルクリックするだけで開きます。インターネットがなければ、Webフォントだけシステムフォントに変わります。

## GitHub Pagesで公開する

1. このフォルダの内容をリポジトリの一番上（root）に上げます。
2. リポジトリの **Settings → Pages** で *Source* を `Deploy from a branch`、ブランチを `main`、フォルダを `/ (root)` に決めます。
3. しばらくすると `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` で目次が開きます。

### 公開後に一度変えること

SNSの共有プレビューが画像を取り込むには、`og:image` が完全なアドレスである必要があります。

| ファイル | 今 | 変える値 |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | 同じ行 | 同じアドレス |

目次の第5章カードは `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` を指しています。5章リポジトリの Pages が有効になっていないと、サムネイルとリンクが開きません。

パッケージの概念IDは現在 `urn:lab:` の接頭辞を使っています。公開アドレスが決まれば変えられます（`docs/KG_00_registry.json` を参照）。6章で新しく登録したIDは70個で、`lab:concept/prompt-engineering` は第5章と一緒に使います。

## 新しい章を追加する

1. `NN_slug.html` の名前で解説ページを上げます（例: `07_xxx.html`）。
2. `thumb_NN.webp`（600×400）と `og_NN.webp`（1200×630）を一緒に上げます。
3. `index.html` の目次にカードを一つコピーして入れ、リンク・タイトル・サムネイルを変えます。章番号は目次カードにだけ書きます。
4. この README の **ページ一覧** 表に一行追加します。
5. `docs/` にその章の仕様書・指示文を入れ、`KG_00_registry.json` に新しい概念IDをマージします。

## 出典と引用

- 原資料: 「第6章 プロンプトエンジニアリングの活用 — 起業プロセスの実習: カフェ・ファッションモール」 講義用の教案
- 引用例: 安尚善 (2026). プロンプトで起業する — カフェとショッピングモールに仕事を任せる8要素フレームワーク. AI研究室 解説 · 生成AI活用戦略, v1.0.
- 高度な技法の文献: ReAct (Yao 他, ICLR 2023), Self-Consistency (Wang 他, ICLR 2023), RAG (Lewis 他, NeurIPS 2020), Tree of Thoughts (Yao 他, NeurIPS 2023), Least-to-Most (Zhou 他, ICLR 2023), Reflexion (Shinn 他, 2023). DOI・ページ数は確認前です。
- BibTeX・RISはページ一番下の **オントロジー・書誌パッケージ** からコピーできます。

## クレジット

- キャラクター: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions)（キャラクターパック v1.1 @ `107ce63`、アバボットを含む）
- 制作ツール: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer スキル
- 表紙の絵: 今はキャラクターパックの絵で作った仮の表紙です。アバボットが登場する新しい表紙は `docs/COVER_06_prompt_startup.md` の指示文で生成する予定です
- フォント: IBM Plex Sans KR（Google Fonts、SIL Open Font License）

## ライセンス

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
まだ決めていません。決まるまではすべての権利を著者が持ちます。四人のキャラクターの権利はキャラクターリポジトリの案内に従います。

---

<a id="uz"></a>

# Generativ AI dan foydalanish strategiyasi — AI laboratoriyasi tushuntirishlari

Bu seriya **«Generativ AI dan foydalanish strategiyasi»** kursi oʻquv qoʻllanmasini har bir bob uchun alohida interaktiv tushuntirish sahifasiga aylantirgan turkumdir.
Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot qahramonlari olib boradi; tajriba, bellashuv va tekshiruv savollari bilan mazmunni oʻzingiz tekshirasiz.

Muallif — Ahn Sangsun (M-Robo kompaniyasi rahbari) · Ahn Sangsun

![Muqova](og_06.webp)

## Til

Bu seriya koreys tilidagi asl nusxa va 6 ta chet tilidagi nusxada koʻrish mumkin.

- Tanlash: sahifaning eng yuqori menyusidagi 🌐 til tanlash kutisidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi marta kirilganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nusxaga oʻtiladi. Tarjima manzili orqali kirilsa, u shunchaki ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshilsa, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` koʻrinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Sahifalar roʻyxati

| Bob | Sahifa | Qamrab olgan mazmun |
|---|---|---|
| 6-bob | [Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki](06_prompt_startup.uz.html) | 8 elementli freymvork (R·T·P·A·S·K·F·C), SMART maqsadlar, segment va qolish vaqti, byudjet cheklovi, ilgʻor usullar (oʻzaro izchillik, namunaviy ovoz berish, REACT, RAG, fikrlash daraxti) |
| 5-bob | [Prompt bilan biznes hisobotini oldindan yozib koʻrish — kafe va moda doʻkoni tarmoq tahlili](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Oldingi bob (boshqa ombor) |

Toʻliq mundarija [`index.html`](index.uz.html) sahifasida.

### 6-bob sahifa tuzilishi

- **Narvon besh pogʻona:** ① bir qatorli savol (prompt yigʻuvchi) → ② rol va maqsad (SMART baholovchi) → ③ siyosat, auditoriya, ohang, bilim (segmentni almashtirish) → ④ format va cheklovlar (byudjet cheklovi tajribasi) → ⑤ ilgʻor usullar (nomlash ogʻirlikli baholash · narx uchta yondashuv birlashtirish · REACT uch aylanish)
- **Bellashuv:** kafe biznes rejasini bir qatorli prompt bilan (Meva pashshasi tadqiqotchisi) yozamizmi yoki 8 elementli prompt bilan (AbaBot)? Hakamlik mezoni — aytilmagan 8 ta talabning qoplanish darajasi (urugʻ qotirilgan, 100 marta)
- **Tekshiruv savollari:** 12 ta savol (3 tasi hisob-kitob)
- **Bilimlar indeksi va toʻplam:** 83 ta tushuncha · 129 ta bogʻlanish. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS ni bitta ZIP da yuklab olish

> Barcha tajribalar **tushuntirish uchun model** boʻlib, haqiqiy AI ni chaqirmaydi. Nomlash ball (misol 6-18), narx tavsiyasi (misol 6-17) va segment qolish vaqti (misol 6-03) kursdagi misol qiymatlar, qolgan raqamlar esa tushuntirish uchun belgilangan. Biznes qarorlari asosi sifatida ishlatmang.

## Papka tuzilishi

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Tushuntirish sahifasi **bitta fayl** boʻlib toʻliq ishlaydi. Rasmlar, qahramonlar va bilim grafigi maʼlumotlari HTML ichida boʻlgani uchun yuklab olib ikki marta bosish kifoya. Internet boʻlmasa, veb shriftlar tizim shriftiga almashadi.

## GitHub Pages da chop etish

1. Bu papka mazmunini omborning eng yuqori (root) qismiga joylang.
2. Ombor **Settings → Pages** boʻlimida *Source* ni `Deploy from a branch`, tarmoqni `main`, papkani `/ (root)` deb belgilang.
3. Bir ozdan keyin `https://adminmrobo.github.io/Gen_AI_strategy_ch06/` manzilida mundarija ochiladi.

### Chop etgandan keyin bir marta oʻzgartiriladigan joy

Ijtimoiy tarmoqda ulashish oldindan koʻrinishi rasmni olishi uchun `og:image` toʻliq manzil boʻlishi kerak.

| Fayllar | Hozir | Almashtiriladigan qiymat |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Shu qator | Shu manzil |

Mundarijadagi 5-bob kartasi `https://adminmrobo.github.io/Gen_AI_strategy_ch05/` ga ishora qiladi. Miniatyura va havola ochilishi uchun 5-bob omborida Pages yoqilgan boʻlishi kerak.

Toʻplamdagi tushuncha ID lari hozir `urn:lab:` old qoʻshimchasidan foydalanadi. Ochiq manzil belgilangach oʻzgartirish mumkin (`docs/KG_00_registry.json` ga qarang). 6-bobda yangi roʻyxatga olingan ID lar soni 70 ta, `lab:concept/prompt-engineering` esa 5-bob bilan birga ishlatiladi.

## Yangi bob qoʻshish

1. Tushuntirish sahifasini `NN_slug.html` nomi bilan yuklang (masalan: `07_xxx.html`).
2. `thumb_NN.webp` (600×400) va `og_NN.webp` (1200×630) ni birga yuklang.
3. `index.html` mundarijasiga bitta karta nusxalab qoʻying va havola, sarlavha, miniatyurani almashtiring. Bob raqami faqat mundarija kartasida yoziladi.
4. Bu README dagi **Sahifalar roʻyxati** jadvaliga bir qator qoʻshing.
5. `docs/` ga shu bobning spetsifikatsiya va koʻrsatmalarini qoʻying, `KG_00_registry.json` ga yangi tushuncha ID larini qoʻshing.

## Manba va iqtibos

- Asl material: «6-bob Prompt muhandisligini qoʻllash — biznes jarayoni amaliyoti: kafe va moda onlayn doʻkoni» kursi oʻquv qoʻllanmasi
- Iqtibos namunasi: Ahn Sangsun (2026). Prompt bilan biznes boshlash — kafe va doʻkonga ish topshirishning 8 elementli freymvorki. AI laboratoriyasi tushuntirish paneli · Generativ AI dan foydalanish strategiyasi, v1.0.
- Ilgʻor usullar adabiyoti: ReAct (Yao va boshqalar, ICLR 2023), Self-Consistency (Wang va boshqalar, ICLR 2023), RAG (Lewis va boshqalar, NeurIPS 2020), Tree of Thoughts (Yao va boshqalar, NeurIPS 2023), Least-to-Most (Zhou va boshqalar, ICLR 2023), Reflexion (Shinn va boshqalar, 2023). DOI va sahifalar hali tekshirilmagan.
- BibTeX·RIS ni sahifa pastidagi **Ontologiya va bibliografiya toʻplami** boʻlimidan nusxalash mumkin.

## Mualliflik

- Qahramonlar: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (qahramonlar toʻplami v1.1 @ `107ce63`, AbaBot bilan)
- Yaratish vositasi: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — ai-lab-explainer koʻnikmasi
- Muqova rasmi: hozircha qahramonlar toʻplami rasmlari bilan yasalgan vaqtinchalik muqova. AbaBot tasvirlangan yangi muqova `docs/COVER_06_prompt_startup.md` koʻrsatmasi bilan yaratiladi
- Shrift: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Litsenziya

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Hali belgilanmagan. Belgilanguncha barcha huquqlar muallifga tegishli. Toʻrt qahramonning huquqlari qahramonlar omboridagi koʻrsatmalarga muvofiq.

---

<a id="ru"></a>

# Стратегия генеративного ИИ — пояснения AI-лаборатории

Серия, в которой каждая глава курса **«Стратегия использования генеративного ИИ»** переложена в одну интерактивную страницу-пояснение.
Ведут четыре персонажа — Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот. Содержание проверяется опытами, поединками и викторинами.

Текст · Ahn Sangsun (генеральный директор M-Robo) · Ahn Sangsun

![Обложка](og_06.webp)

## Язык

Серия доступна на корейском языке (оригинал) и на 6 переводах.

- Как выбрать: в верхнем меню выберите поле 🌐 Язык или баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автопереход: при первом входе на корейскую страницу, если язык браузера поддерживается, открывается перевод на этом языке. Адрес перевода открывается сразу.
- Добавьте к адресу `?lang=en`, например, чтобы сразу открыть на нужном языке.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Список страниц

| Глава | Страница | Содержание |
|---|---|---|
| Глава 6 | [Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов](06_prompt_startup.ru.html) | Схема из 8 элементов (R·T·P·A·S·K·F·C), цели SMART, сегменты и время пребывания, бюджетные ограничения, продвинутые методы (самосогласованность, голосование по выборкам, REACT, RAG, дерево мыслей) |
| Глава 5 | [Предварительная бизнес-книга через промпты — анализ отрасли: кафе и модный интернет-магазин](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Предыдущая глава (другое хранилище) |

Полное оглавление — в [`index.html`](index.ru.html).

### Структура страниц главы 6

- **Лестница из пяти ступеней:** ① одна строка-вопрос (сборщик промпта) → ② роль и цель (судья SMART) → ③ политика, аудитория, тон, знания (замена сегментов) → ④ формат и ограничения (эксперимент с бюджетом) → ⑤ продвинутые методы (взвешенная оценка названий · три подхода к ценообразованию · три цикла REACT)
- **Поединок:** план открытия кафе — одной строкой промпта (Исследователь-дрозофила) или промптом из 8 элементов (АбаБот)? Критерий — доля попаданий в 8 невысказанных требований (фиксированный seed, 100 прогонов)
- **Викторина:** 12 вопросов (3 из них — расчётные)
- **Указатель знаний и пакет:** 83 понятия · 129 связей. JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS — скачиваются одним ZIP

> Все опыты — **учебные модели** и не обращаются к настоящему ИИ. Оценки названий (пример 6-18), рекомендуемая цена (пример 6-17) и время пребывания сегментов (пример 6-03) — примерные значения из курса, остальные числа заданы для пояснения. Не используйте их как основание для решений о бизнесе.

## Структура папок

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Страница-пояснение **полностью в одном файле**. Рисунки, персонажи и данные графа знаний находятся внутри HTML, поэтому достаточно скачать и открыть двойным щелчком. Без интернета веб-шрифт заменяется системным.

## Публикация на GitHub Pages

1. Загрузите содержимое этой папки в корень репозитория.
2. В репозитории откройте **Settings → Pages** и задайте *Source*: `Deploy from a branch`, ветка `main`, папка `/ (root)`.
3. Через некоторое время оглавление откроется по адресу `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Что поменять один раз после публикации

Чтобы превью в соцсетях показывало картинку, `og:image` должен быть полным адресом.

| Файлы | Сейчас | Заменить на |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Та же строка | Тот же адрес |

Карточка главы 5 в оглавлении указывает на `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Чтобы миниатюра и ссылка открывались, в репозитории главы 5 должен быть включён Pages.

Идентификаторы понятий в пакете сейчас используют префикс `urn:lab:`. Когда будет выбран публичный адрес, их можно заменить (см. `docs/KG_00_registry.json`). В главе 6 зарегистрировано 70 новых ID; `lab:concept/prompt-engineering` используется вместе с главой 5.

## Добавление новой главы

1. Загрузите страницу-пояснение под именем `NN_slug.html` (например, `07_xxx.html`).
2. Загрузите `thumb_NN.webp` (600×400) и `og_NN.webp` (1200×630).
3. Скопируйте одну карточку в оглавление `index.html` и поменяйте ссылку, название и миниатюру. Номер главы указывается только на карточке оглавления.
4. Добавьте строку в таблицу **Список страниц** этого README.
5. Положите спецификацию и инструкции главы в `docs/` и объедините новые ID понятий с `KG_00_registry.json`.

## Источники и цитирование

- Первоисточник: «Глава 6. Практическое применение промпт-инжиниринга — практикум по созданию бизнеса: кафе и модный интернет-магазин», учебные материалы курса
- Пример ссылки: Ahn Sangsun (2026). Создание бизнеса с промптами — 8-элементная схема для заказов кафе и интернет-магазинов. Пояснения AI-лаборатории · Стратегия использования генеративного ИИ, v1.0.
- Литература по продвинутым методам: ReAct (Yao et al., ICLR 2023), Self-Consistency (Wang et al., ICLR 2023), RAG (Lewis et al., NeurIPS 2020), Tree of Thoughts (Yao et al., NeurIPS 2023), Least-to-Most (Zhou et al., ICLR 2023), Reflexion (Shinn et al., 2023). DOI и номера страниц ещё не проверены.
- BibTeX и RIS можно скопировать в разделе **Пакет онтологии и библиографии** внизу страницы.

## Авторство

- Персонажи: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (набор персонажей v1.1 @ `107ce63`, включая АбаБота)
- Инструмент создания: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — навык ai-lab-explainer
- Обложка: пока временная, из изображений набора персонажей. Новая обложка с АбаБотом будет создана по инструкции `docs/COVER_06_prompt_startup.md`
- Шрифт: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Лицензия

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Пока не определена. До её определения все права принадлежат автору. Права на четырёх персонажей регулируются инструкциями в репозитории персонажей.

---

<a id="vi"></a>

# Chiến lược ứng dụng AI tạo sinh — Giải thích Phòng thí nghiệm AI

Đây là loạt bài chuyển **giáo trình "Chiến lược ứng dụng AI tạo sinh"** thành một trang giải thích tương tác cho mỗi chương.
Bốn nhân vật Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt, và bạn tự kiểm chứng nội dung qua thí nghiệm, đối đầu và câu hỏi trắc nghiệm.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo) · Ahn Sangsun

![Bìa](og_06.webp)

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Chọn ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/Gen_AI_strategy_ch06/index.vi.html) |
<!-- /i18n:langtable -->

## Danh sách trang

| Chương | Trang | Nội dung |
|---|---|---|
| Chương 6 | [Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến](06_prompt_startup.vi.html) | Khung 8 yếu tố (R·T·P·A·S·K·F·C), mục tiêu SMART, phân khúc và thời gian lưu lại, ràng buộc ngân sách, kỹ thuật nâng cao (self-consistency, bỏ phiếu lấy mẫu, REACT, RAG, cây suy nghĩ) |
| Chương 5 | [Viết trước sổ sách khởi nghiệp bằng prompt — phân tích ngành quán cà phê và trung tâm thời trang trực tuyến](https://github.com/adminmrobo/Gen_AI_strategy_ch05) | Chương trước (kho khác) |

Mục lục đầy đủ xem tại [`index.html`](index.vi.html).

### Cấu trúc trang chương 6

- **Thang bậc năm bước:** ① câu hỏi một dòng (bộ lắp ráp prompt) → ② vai trò · mục tiêu (bộ chấm SMART) → ③ chính sách · đối tượng · giọng điệu · tri thức (thay thế phân khúc) → ④ định dạng · ràng buộc (thí nghiệm ràng buộc ngân sách) → ⑤ kỹ thuật nâng cao (chấm điểm trọng số đặt tên · tích hợp ba cách tiếp cận giá · ba vòng REACT)
- **Đối đầu:** viết kế hoạch khởi nghiệp quán cà phê bằng prompt một dòng (Nhà nghiên cứu Ruồi giấm) hay prompt tám yếu tố (AbaBot). Tiêu chí phân xử là tỷ lệ đáp ứng 8 yêu cầu ngầm (cố định hạt giống, 100 lần)
- **Trắc nghiệm kiểm tra:** 12 câu (3 câu tính toán)
- **Chỉ mục tri thức · gói:** 83 khái niệm · 129 quan hệ. Tải về một tệp ZIP gồm JSON · JSON-LD · Turtle · CSV · CSL-JSON · BibTeX · RIS

> Các thí nghiệm đều là **mô hình minh họa** và không gọi AI thật. Điểm đặt tên (ví dụ 6-18), giá khuyến nghị (ví dụ 6-17), thời gian lưu lại theo phân khúc (ví dụ 6-03) là giá trị ví dụ trong giáo trình; các số còn lại là giá trị đặt cho mục đích minh họa. Đừng dùng làm căn cứ cho quyết định khởi nghiệp.

## Cấu trúc thư mục

```
.
├── index.html                 # 시리즈 목차 (표지)
├── 06_prompt_startup.html     # 제6장 해설 페이지 (단일 파일: 그림·캐릭터·데이터 포함)
├── cover_06_960.webp          # 목차 표지 그림
├── thumb_06.webp              # 목차 카드 썸네일 (600×400)
├── og_06.webp                 # 공유 미리보기 (1200×630)
├── .nojekyll                  # GitHub Pages가 파일을 그대로 내보내도록
├── README.md
└── docs/
    ├── IMG_06_prompt_startup.md     # 이미지 제작 명세서 (매니페스트 포함)
    ├── COVER_06_prompt_startup.md   # 표지 생성 지시문 (Genspark용)
    └── KG_00_registry.json          # 시리즈 지식 그래프 ID 등록부 (05 + 06)
```

Trang giải thích **hoàn chỉnh trong một tệp**. Hình ảnh, nhân vật và dữ liệu đồ thị tri thức đều nằm trong HTML, nên chỉ cần tải về và nhấp đúp là mở được. Khi không có mạng, phông chữ web sẽ chuyển sang phông hệ thống.

## Công khai bằng GitHub Pages

1. Đưa nội dung thư mục này lên tầng gốc (root) của kho.
2. Trong kho, vào **Settings → Pages** và đặt *Source* là `Deploy from a branch`, nhánh `main`, thư mục `/ (root)`.
3. Sau một lúc, mục lục sẽ mở tại `https://adminmrobo.github.io/Gen_AI_strategy_ch06/`.

### Một việc cần đổi sau khi công khai

Để bản xem trước chia sẻ mạng xã hội lấy được hình ảnh, `og:image` phải là địa chỉ đầy đủ.

| Tệp | Hiện tại | Giá trị cần đổi |
|---|---|---|
| `index.html` | `<meta property="og:image" content="og_06.webp">` | `https://adminmrobo.github.io/Gen_AI_strategy_ch06/og_06.webp` |
| `06_prompt_startup.html` | Cùng dòng | Cùng địa chỉ |

Thẻ chương 5 trong mục lục trỏ tới `https://adminmrobo.github.io/Gen_AI_strategy_ch05/`. Pages của kho chương 5 phải được bật thì ảnh thu nhỏ và liên kết mới mở được.

Các ID khái niệm trong gói hiện dùng tiền tố `urn:lab:`. Khi địa chỉ công khai được quyết định có thể đổi (xem `docs/KG_00_registry.json`). Chương 6 đăng ký mới 70 ID, và `lab:concept/prompt-engineering` được dùng chung với chương 5.

## Thêm chương mới

1. Đăng trang giải thích với tên `NN_slug.html` (ví dụ: `07_xxx.html`).
2. Đăng cùng `thumb_NN.webp` (600×400) và `og_NN.webp` (1200×630).
3. Trong mục lục `index.html`, sao chép một thẻ và đổi liên kết, tiêu đề, ảnh thu nhỏ. Số chương chỉ ghi trên thẻ mục lục.
4. Thêm một dòng vào bảng **Danh sách trang** của README này.
5. Đặt đặc tả và chỉ dẫn của chương vào `docs/`, rồi gộp ID khái niệm mới vào `KG_00_registry.json`.

## Nguồn và trích dẫn

- Tài liệu gốc: giáo trình giảng dạy "Chương 6 Ứng dụng kỹ thuật prompt — Thực hành quy trình khởi nghiệp: quán cà phê · trung tâm thời trang trực tuyến"
- Ví dụ trích dẫn: Ahn Sangsun (2026). Khởi nghiệp với prompt — khung 8 yếu tố giao việc cho quán cà phê và trung tâm thương mại trực tuyến. Chỉ mục AI Phòng thí nghiệm · Chiến lược ứng dụng AI tạo sinh, v1.0.
- Tài liệu về kỹ thuật nâng cao: ReAct (Yao và cộng sự, ICLR 2023), Self-Consistency (Wang và cộng sự, ICLR 2023), RAG (Lewis và cộng sự, NeurIPS 2020), Tree of Thoughts (Yao và cộng sự, NeurIPS 2023), Least-to-Most (Zhou và cộng sự, ICLR 2023), Reflexion (Shinn và cộng sự, 2023). DOI và số trang chưa được xác nhận.
- Có thể sao chép BibTeX·RIS từ **Gói bản thể học · thư mục** ở cuối trang.

## Tín dụng

- Nhân vật: [adminmrobo/fruitfly-lab-expressions](https://github.com/adminmrobo/fruitfly-lab-expressions) (bộ nhân vật v1.1 @ `107ce63`, gồm AbaBot)
- Công cụ tạo: [adminmrobo/ahnboat_lab_explainer](https://github.com/adminmrobo/ahnboat_lab_explainer) — kỹ năng ai-lab-explainer
- Ảnh bìa: hiện là ảnh bìa tạm làm từ tranh trong bộ nhân vật. Ảnh bìa mới có AbaBot sẽ được tạo theo chỉ dẫn `docs/COVER_06_prompt_startup.md`.
- Phông chữ: IBM Plex Sans KR (Google Fonts, SIL Open Font License)

## Giấy phép

<!-- 라이선스를 정하면 여기에 적고 LICENSE 파일을 추가하세요. 예: 글·그림 CC BY-NC 4.0, 코드 MIT -->
Chưa quyết định. Cho đến khi quyết định, mọi quyền thuộc về tác giả. Quyền đối với bốn nhân vật tuân theo hướng dẫn trong kho nhân vật.
