<a id="top"></a>
<div align="center">

# 🤖 n8n Multi-Agent Software Factory Blueprint
### Multi-Agent Study Blueprint · Blueprint de estudo multiagente

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=Study+the+workflow+before+running+anything;Keep+the+blueprint+and+the+examples;Review+the+redacted+JSON+as+the+artifact;Use+the+images+to+understand+the+flow" alt="Project Typing Banner" />

<p>
  <kbd>🤖 n8n blueprint</kbd>&nbsp;
  <kbd>🧩 Redacted workflow</kbd>&nbsp;
  <kbd>🗂️ JSON artifacts</kbd>&nbsp;
  <kbd>📄 All rights reserved</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=git,github&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>
## 🇺🇸 English Documentation

> **A redacted n8n blueprint that documents the study, not a runnable factory.**

This repository captures a multi-agent n8n software-factory design for data science work. The included JSON files and images are the deliverable; prompts, personas, JavaScript orchestration, cost formulas, and API endpoints were intentionally removed so the workflow does not execute as production automation.

<p align="center">
  <a href="#en-overview">Overview</a> ·
  <a href="#en-features">Features</a> ·
  <a href="#en-previews">Previews</a> ·
  <a href="#en-stack">Stack</a> ·
  <a href="#en-architecture">Architecture</a> ·
  <a href="#en-setup">Setup</a> ·
  <a href="#en-usage">Usage</a> ·
  <a href="#en-security">Security</a> ·
  <a href="#en-license">License</a>
</p>

> [!IMPORTANT]
> The published JSON is intentionally redacted. The blueprint is the main artifact, the example files are generic, and the code nodes are not meant to run as-is.

<a id="en-overview"></a>
### 🎯 Overview

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>What it solves</h4>
      <ul>
        <li>Explains how a large multi-agent flow is split into clear stages.</li>
        <li>Shows how review, correction, and delivery are separated.</li>
        <li>Provides images and JSON for study, review, and discussion.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Who it's for</h4>
      <ul>
        <li>People studying n8n orchestration and multi-agent design.</li>
        <li>Teams that need a blueprint before building a live workflow.</li>
        <li>Readers who want a redacted reference rather than an executable template.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-features"></a>
### ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Workflow structure</h4>
      <ul>
        <li>The repository preserves the full study topography in JSON form.</li>
        <li>Stages cover intake, planning, task generation, assembly, review, security, correction, documentation, and validation.</li>
        <li>The correction loop is bounded, so the design stops after a limited number of retries.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Study materials</h4>
      <ul>
        <li>`assets/` contains workflow screenshots and an architecture diagram.</li>
        <li>`examples/` contains generic sample payloads and reports.</li>
        <li>The blueprint and the redacted JSON are both part of the study package.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="en-previews"></a>
### 🖼️ Visual Previews

<details>
<summary><strong>Open the workflow images</strong></summary>

<p align="center">
  <img src="assets/workflow_part1_intake_planning.png" alt="Workflow intake and planning" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part2_audit_delivery.png" alt="Workflow audit and delivery" width="100%" />
</p>

<p align="center">
  <img src="assets/architecture_diagram.png" alt="Architecture diagram" width="100%" />
</p>

</details>

<a id="en-stack"></a>
### 🧰 Technology Stack

| Area | What is used |
| --- | --- |
| Orchestration concept | n8n |
| Artifacts | JSON workflows, sample reports, sample prompts |
| Reference visuals | PNG diagrams in `assets/` |
| Status | Redacted study blueprint |

<a id="en-architecture"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart LR
  A[Chat intake] --> B[Requirements and planning]
  B --> C[Task generation]
  C --> D[Assembly and delivery]
  D --> E[Security review]
  E --> F[Correction loop]
  F --> G[Documentation]
  G --> H[Validation]
  H --> I[ZIP delivery]
```

<a id="en-setup"></a>
### 🚀 Prerequisites, Installation & Configuration

> [!NOTE]
> There is no runnable deployment to configure here. This repository is for inspection and study.

<details>
<summary><strong>Inspect the repository</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science.git
cd n8n-multi-agent-software-factory-data-science
ls workflow assets examples
```

</details>

<a id="en-usage"></a>
### 💻 Usage, Commands & Examples

Open the JSON workflow and the images in your editor to follow the design path from intake to delivery. The `examples/` folder contains generic payloads that illustrate the expected structure without exposing sensitive implementation details.

<details>
<summary><strong>Primary files</strong></summary>

| File or folder | Purpose |
| --- | --- |
| `workflow/multi_agent_software_factory_blueprint.json` | Main blueprint for the study. |
| `workflow/multi_agent_software_factory.json` | Redacted workflow copy included with the repository. |
| `assets/` | Screenshots and architecture diagram. |
| `examples/` | Generic sample prompt, state, and delivery report. |

</details>

<a id="en-security"></a>
### 🛡️ Security & Limitations

> [!WARNING]
> This repository does not ship runnable prompts, code, or API endpoints. It is a reference artifact, not a production workflow.

- The published JSON is intentionally non-executable.
- The example files are generic and are not meant to expose private project data.
- Models mentioned in the original study are historical references only.
- This repository has no automated test suite because it is a blueprint package, not an app.

<a id="en-license"></a>
### 📄 License

All rights reserved (`LICENSE`).

[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)

---

<a id="portugues"></a>
## 🇧🇷 Documentação em Português

> **Um blueprint n8n redigido para documentar o estudo, não uma fábrica executável.**

Este repositório registra um desenho de fábrica multiagente em n8n para trabalho de ciência de dados. Os arquivos JSON e as imagens incluídos são o entregável; prompts, personas, JavaScript de orquestração, fórmulas de custo e endpoints de API foram removidos de propósito para que o workflow não execute como automação de produção.

<p align="center">
  <a href="#pt-visao-geral">Visão Geral</a> ·
  <a href="#pt-funcionalidades">Funcionalidades</a> ·
  <a href="#pt-previas">Prévia Visual</a> ·
  <a href="#pt-stack">Stack</a> ·
  <a href="#pt-arquitetura">Arquitetura</a> ·
  <a href="#pt-configuracao">Pré-requisitos e Configuração</a> ·
  <a href="#pt-uso">Uso</a> ·
  <a href="#pt-seguranca">Segurança</a> ·
  <a href="#pt-licenca">Licença</a>
</p>

> [!IMPORTANT]
> O JSON publicado é intencionalmente redigido. O blueprint é o artefato principal, os exemplos são genéricos e os nós de código não foram feitos para rodar como estão.

<a id="pt-visao-geral"></a>
### 🎯 Visão Geral

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>O que resolve</h4>
      <ul>
        <li>Explica como um fluxo grande multiagente é dividido em etapas claras.</li>
        <li>Mostra como revisão, correção e entrega são separadas.</li>
        <li>Entrega imagens e JSON para estudo, revisão e conversa.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Para quem é</h4>
      <ul>
        <li>Pessoas estudando orquestração em n8n e desenho multiagente.</li>
        <li>Times que precisam de um blueprint antes de construir um workflow vivo.</li>
        <li>Leitores que querem uma referência redigida, não um template executável.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-funcionalidades"></a>
### ✨ Principais Funcionalidades

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Estrutura do workflow</h4>
      <ul>
        <li>O repositório preserva a topologia completa do estudo em JSON.</li>
        <li>As etapas cobrem intake, planejamento, geração de tarefas, montagem, revisão, segurança, correção, documentação e validação.</li>
        <li>O laço de correção tem limite, então o desenho para após um número restrito de tentativas.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Materiais de estudo</h4>
      <ul>
        <li>`assets/` contém capturas do workflow e um diagrama de arquitetura.</li>
        <li>`examples/` contém payloads e relatórios genéricos.</li>
        <li>O blueprint e o JSON redigido fazem parte do pacote de estudo.</li>
      </ul>
    </td>
  </tr>
</table>

<a id="pt-previas"></a>
### 🖼️ Prévia Visual

<details>
<summary><strong>Abrir as imagens do workflow</strong></summary>

<p align="center">
  <img src="assets/workflow_part1_intake_planning.png" alt="Intake e planejamento do workflow" width="100%" />
</p>

<p align="center">
  <img src="assets/workflow_part2_audit_delivery.png" alt="Auditoria e entrega do workflow" width="100%" />
</p>

<p align="center">
  <img src="assets/architecture_diagram.png" alt="Diagrama de arquitetura" width="100%" />
</p>

</details>

<a id="pt-stack"></a>
### 🧰 Stack Tecnológica

| Área | O que é usado |
| --- | --- |
| Conceito de orquestração | n8n |
| Artefatos | Workflows JSON, relatórios de exemplo, prompts de exemplo |
| Visuais de referência | Diagramas PNG em `assets/` |
| Estado | Blueprint de estudo redigido |

<a id="pt-arquitetura"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart LR
  A[Intake de conversa] --> B[Requisitos e planejamento]
  B --> C[Geração de tarefas]
  C --> D[Montagem e entrega]
  D --> E[Revisão de segurança]
  E --> F[Laço de correção]
  F --> G[Documentação]
  G --> H[Validação]
  H --> I[Entrega em ZIP]
```

<a id="pt-configuracao"></a>
### 🚀 Pré-requisitos, Instalação & Configuração

> [!NOTE]
> Não existe implantação executável para configurar aqui. Este repositório é para inspeção e estudo.

<details>
<summary><strong>Inspecionar o repositório</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science.git
cd n8n-multi-agent-software-factory-data-science
ls workflow assets examples
```

</details>

<a id="pt-uso"></a>
### 💻 Uso, Comandos & Exemplos

Abra o workflow JSON e as imagens no editor para seguir o caminho do desenho desde o intake até a entrega. A pasta `examples/` contém payloads genéricos que ilustram a estrutura esperada sem expor detalhes sensíveis de implementação.

<details>
<summary><strong>Arquivos principais</strong></summary>

| Arquivo ou pasta | Finalidade |
| --- | --- |
| `workflow/multi_agent_software_factory_blueprint.json` | Blueprint principal do estudo. |
| `workflow/multi_agent_software_factory.json` | Cópia redigida do workflow incluída no repositório. |
| `assets/` | Capturas e diagrama de arquitetura. |
| `examples/` | Prompt, estado e relatório de entrega genéricos. |

</details>

<a id="pt-seguranca"></a>
### 🛡️ Segurança & Limitações

> [!WARNING]
> Este repositório não traz prompts, código ou endpoints de API executáveis. Ele é um artefato de referência, não um workflow de produção.

- O JSON publicado é intencionalmente não executável.
- Os arquivos de exemplo são genéricos e não foram feitos para expor dados privados.
- Os modelos citados no estudo original são apenas referência histórica.
- Este repositório não tem suíte automática de testes porque é um pacote de blueprint, não um aplicativo.

<a id="pt-licenca"></a>
### 📄 Licença

Todos os direitos reservados (`LICENSE`).

[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)
