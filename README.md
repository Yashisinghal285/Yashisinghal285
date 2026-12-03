<!-- Header Banner -->
<p align="center">
  <img src="./assets/header.svg?v=3" alt="Yashi Singhal" width="100%" />
</p>

<!-- Contact Links -->
<p align="center">
  <a href="https://linkedin.com/in/yashisinghal-java">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:yashi.singhal410@gmail.com">
    <img src="https://img.shields.io/badge/Email-21262D?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/Yashisinghal285">
    <img src="https://img.shields.io/badge/GitHub-161B22?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

---

### About

Software developer (BCA '26) focused on **backend systems**, **cloud-native infrastructure**, and **distributed observability**. I actively contribute upstream across **CNCF (OpenTelemetry, Meshery / Layer5)**, **Apache Software Foundation (Maven)**, **Apicurio**, and **AsyncAPI** in **Java**, **Go**, and **TypeScript**.

<p align="center">
  <img src="./assets/impact.svg?v=3" alt="Open Source Impact" width="100%" />
</p>

---

### Open Source Contributions

<table width="100%">
<tr>
<td width="33%" valign="top">

#### OpenTelemetry (`CNCF`)
- Authored **TanStack AI middleware** emitting official GenAI semantic conventions with concurrency-safe `WeakMap` wrapping ([`#3865`](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3865))
- Added native OpenTelemetry log levels & transport dependency support in **Winston** ([`#3740`](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3740), [`#3776`](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3776))
- Added `network.protocol.version` tracking on **Undici** HTTP client spans ([`#3737`](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3737))

</td>
<td width="33%" valign="top">

#### Meshery & Layer5 (`CNCF`)
- Fixed duplicate & cross-scope RBAC ghost relationships in **Meshery's Go policy engine** via anchored regex matching ([`#22147`](https://github.com/meshery/meshery/pull/22147))
- Built **WCAG keyboard navigation & focus-trap** modal accessibility ([`#1274`](https://github.com/layer5io/docs/pull/1274))
- Automated `gh-pages` **CI preview pruning** & fixed mobile search clipping ([`#378`](https://github.com/layer5io/getnighthawk/pull/378), [`#1367`](https://github.com/layer5io/docs/pull/1367), [`#381`](https://github.com/layer5io/getnighthawk/pull/381))

</td>
<td width="34%" valign="top">

#### Apache Maven & Apicurio
- Migrated core **Maven 4 event loggers** to the v4 API ([`#13585`](https://github.com/apache/maven/pull/13585))
- Fixed Maven 4 `jvm.config` startup bug caused by JVM stderr notices ([`#13447`](https://github.com/apache/maven/pull/13447))
- Refactored **Apicurio Registry** REST mappers & UI SDK client ([`#10150`](https://github.com/Apicurio/apicurio-registry/pull/10150), [`#10071`](https://github.com/Apicurio/apicurio-registry/pull/10071)) and fixed **Kiota** Jackson serialization edge cases ([`#395`](https://github.com/kiota-community/kiota-java-extra/pull/395), [`#394`](https://github.com/kiota-community/kiota-java-extra/pull/394))

</td>
</tr>
</table>

<details>
<summary><b>View complete pull request ledger</b></summary>
<br>

| Repository | Pull Request | Summary | Status |
| :--- | :--- | :--- | :--- |
| `apache/maven` | [**#13585**](https://github.com/apache/maven/pull/13585) | Migrate event loggers to Maven 4 API (`#13467`) | Merged |
| `apache/maven` | [**#13447**](https://github.com/apache/maven/pull/13447) | Filter JVM stderr notices from `jvm.config` (`#13405`) | Merged |
| `open-telemetry/opentelemetry-js-contrib` | [**#3740**](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3740) | Support native OTel log levels & severity mapping in Winston | Merged |
| `open-telemetry/opentelemetry-js-contrib` | [**#3776**](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3776) | Add `@opentelemetry/winston-transport` peer dependency | Merged |
| `open-telemetry/opentelemetry-js-contrib` | [**#3737**](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3737) | Set `network.protocol.version` on Undici client spans | Merged |
| `layer5io/docs` | [**#1367**](https://github.com/layer5io/docs/pull/1367) | Prevent search bar & toggle clipping on mobile viewports | Merged |
| `layer5io/getnighthawk` | [**#381**](https://github.com/layer5io/getnighthawk/pull/381) | Include `blowhorn-ai` in help-wanted search query | Merged |
| `layer5io/docs` | [**#1241**](https://github.com/layer5io/docs/pull/1241) | Clarify email verification steps | Merged |
| `Apicurio/apicurio-registry` | [**#10150**](https://github.com/Apicurio/apicurio-registry/pull/10150) | Resolve API surface once across REST exception mappers | Merged |
| `Apicurio/apicurio-registry` | [**#10071**](https://github.com/Apicurio/apicurio-registry/pull/10071) | Use generated SDK client for artifact version content requests | Merged |
| `kiota-community/kiota-java-extra` | [**#395**](https://github.com/kiota-community/kiota-java-extra/pull/395) | Return `null` in `getChildNode` when property is missing | Merged |
| `kiota-community/kiota-java-extra` | [**#394**](https://github.com/kiota-community/kiota-java-extra/pull/394) | Fallback to UTC for timestamps without offset | Merged |
| `asyncapi/generator` | [**#2264**](https://github.com/asyncapi/generator/pull/2264) | Enforce `'Approved Issue'` check in PR CI workflow | Merged |
| `processing/p5.js` | [**#8965**](https://github.com/processing/p5.js/pull/8965) | Add `p5.strands` documentation & color function examples | Merged |
| `meshery/meshery` | [**#22147**](https://github.com/meshery/meshery/pull/22147) | Fix duplicate & cross-scope RBAC matching in Go policy engine | In Review |
| `open-telemetry/opentelemetry-js-contrib` | [**#3865**](https://github.com/open-telemetry/opentelemetry-js-contrib/pull/3865) | Add `@opentelemetry/tanstack-ai` middleware (`#3668`) | In Review |
| `Apicurio/apicurio-registry` | [**#10417**](https://github.com/Apicurio/apicurio-registry/pull/10417) | Fix concurrent Jandex test index race in Quarkus integration tests | In Review |
| `layer5io/docs` | [**#1274**](https://github.com/layer5io/docs/pull/1274) | Make image modal keyboard-accessible with focus management | Approved / In Review |
| `layer5io/getnighthawk` | [**#378**](https://github.com/layer5io/getnighthawk/pull/378) | Automate `gh-pages` PR preview pruning & retention CI | Approved / In Review |
| `meshery/meshery` | [**#22092**](https://github.com/meshery/meshery/pull/22092) | Add PR peer review guide & collaborative review workflow | In Review |
| `meshery/meshery` | [**#22039**](https://github.com/meshery/meshery/pull/22039) | Design 3-Tier Kubernetes Web Application pattern | In Review |

</details>

---

### Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Java, Go, TypeScript, JavaScript, Python, SQL |
| **Backend & Frameworks** | Spring Boot, Quarkus, FastAPI, Node.js, Next.js, React |
| **Cloud Native & Observability** | OpenTelemetry, Kubernetes, Docker, Meshery, GitHub Actions |
| **Databases & Tools** | PostgreSQL, MySQL, Git, Maven, JUnit, Playwright |

<p align="center">
  <img src="https://skillicons.dev/icons?i=java,spring,go,ts,js,react,nextjs,postgres,mysql,fastapi,docker,git,github,vscode&perline=7" alt="Tech Stack Icons"/>
</p>

---

### Selected Projects

<table width="100%">
<tr>
<td width="50%" valign="top">

#### ClientFlow CRM
Full-stack CRM platform for managing enterprise leads, contacts, accounts, deals, and sales pipelines with modular REST APIs and relational persistence.

`Next.js` · `TypeScript` · `FastAPI` · `PostgreSQL` · `TailwindCSS`

</td>
<td width="50%" valign="top">

#### NeuroTrade
Market intelligence platform aggregating company filings, live news streams, and analytical views for structured investment research.

`TypeScript` · `React` · `FastAPI` · `PostgreSQL` · `REST APIs`

</td>
</tr>
</table>

---

### GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Yashisinghal285&theme=github-dark&hide_border=true&background=0D1117&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF&sideNums=F0F6FC&currStreakNum=F0F6FC&dates=8B949E" alt="GitHub Streak Stats"/>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Yashisinghal285&color=30363D&style=flat-square&label=PROFILE%20VIEWS" alt="Profile Views"/>
</p>
