<a id="top"></a>

<div align="center">

# 🏭 n8n Software Factory · Data Science Blueprint

### Multi-agent orchestration map · Mapa de orquestração multiagente

<p>
  <a href="#english"><kbd>🇺🇸 English Version</kbd></a>
  &nbsp;&nbsp;
  <a href="#portugues"><kbd>🇧🇷 Versão em Português</kbd></a>
</p>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3200&pause=1000&color=A855F7&center=true&vCenter=true&width=760&lines=34+n%C3%B3s+e+as+liga%C3%A7%C3%B5es+do+fluxo;Intake%2C+planejamento%2C+execu%C3%A7%C3%A3o;Revis%C3%A3o+paralela+e+corre%C3%A7%C3%A3o;Blueprint+de+arquitetura%2C+n%C3%A3o+template" alt="Project Typing Banner" />

<p>
  <kbd>🧭 Blueprint de arquitetura</kbd>&nbsp;<kbd>⚙️ n8n</kbd>&nbsp;<kbd>🔒 Todos os direitos reservados</kbd>
</p>

<p>
  <img src="https://skillicons.dev/icons?i=github,git&theme=dark" alt="Tech Stack" />
</p>

</div>

---

<a id="english"></a>

## 🇺🇸 English Documentation

> **A map of how a long multi-agent pipeline is divided, not a workflow to run.**

This repository documents a study blueprint for a data-science software factory in n8n. The published JSON keeps the topology — **34 nodes** and their connections — with prompts, personas, orchestration JavaScript, cost formulas and API addresses removed on purpose. It is an orchestration map for study and reference.

> [!IMPORTANT]
> **Blueprint / architecture project.** The published JSON does not execute by design: code nodes were replaced with snippets that fail if run, and no API is called. License: **all rights reserved**.

<p align="center">
  <kbd><a href="#en-overview">🎯 Overview</a></kbd>
  <kbd><a href="#en-features">✨ What you can see</a></kbd>
  <kbd><a href="#en-architecture">🏗️ Architecture</a></kbd>
  <kbd><a href="#en-install">🚀 How to inspect</a></kbd>
  <kbd><a href="#en-limits">🛡️ Limits</a></kbd>
  <kbd><a href="#en-license">📄 License</a></kbd>
</p>

<a id="en-overview"></a>
### 🎯 Overview

<table>
<tr>
<td width="50%" valign="top">
<h4>Problem</h4>
<ul>
<li>A multi-agent pipeline is hard to reason about as a single drawing.</li>
<li>Planning, execution, cost control and review are usually mixed together.</li>
<li>Publishing a working workflow would expose prompts and credentials.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Who it is for</h4>
<ul>
<li>People studying n8n orchestration and multi-agent design.</li>
<li>Anyone who wants to see how to split intake, planning and review.</li>
<li>Readers looking for an architecture reference, not an importable template.</li>
</ul>
</td>
</tr>
</table>

<a id="en-what-you-can-see"></a>
### ✨ What you can see

<table>
<tr>
<td width="50%" valign="top">
<h4>In the repository</h4>
<ul>
<li><code>workflow/multi_agent_software_factory_blueprint.json</code> with 34 nodes and their links.</li>
<li><code>assets/workflow_part1_intake_planning.png</code> — intake and planning.</li>
<li><code>assets/workflow_part2_audit_delivery.png</code> — review and delivery.</li>
<li><code>assets/architecture_diagram.png</code> — overall architecture.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Illustrative examples</h4>
<ul>
<li><code>examples/sample_DELIVERY_REPORT.json</code></li>
<li><code>examples/sample_PROJECT_STATE.json</code></li>
<li><code>examples/sample_module_prompt.md</code></li>
<li>Generic content, shown only to illustrate the report format.</li>
</ul>
</td>
</tr>
</table>

<a id="en-technology-stack"></a>
### 🧰 Technology Stack

| Layer | Technology |
| --- | --- |
| Orchestration (design) | n8n |
| Roles in the drawing | `gpt-4.1`, `deepseek-chat` |
| Format | JSON workflow export, PNG diagrams, Markdown |

<a id="en-architecture-flows"></a>
### 🏗️ Architecture & Flows

```mermaid
flowchart TD
    F[Form / request] --> R[Intake]
    R --> P1[Planning 1]
    P1 --> P2[Planning 2]
    P2 --> L{Task loop}
    L --> S[Specialist<br/>data · data engineering · ML · automation · scraping · full stack]
    S --> L
    L --> B[Cost limit check]
    B --> R1[Review]
    R1 --> R2[Security review]
    R2 --> FIX{Serious issue?}
    FIX -->|yes| C[Correction<br/>up to 3 attempts]
    C --> R1
    FIX -->|no| ZIP[(Delivery ZIP)]
```

```mermaid
flowchart LR
    W[blueprint JSON<br/>34 nodes] --> I[Images in assets]
    W --> E[Examples in examples]
    I --> A[Architecture study]
    E --> A
```

<a id="en-how-to-inspect"></a>
### 🚀 How to inspect

<details>
<summary><strong>Reading the blueprint</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science.git
cd n8n-multi-agent-software-factory-data-science
python -c "import json;d=json.load(open('workflow/multi_agent_software_factory_blueprint.json'));print(len(d['nodes']),'nodes')"
```

Open the PNG files in `assets/` to read the flow, and inspect the JSON to see node names and connections.
</details>

<a id="en-security-limitations"></a>
### 🛡️ Security & Limitations

<table>
<tr>
<td width="50%" valign="top">
<h4>Security</h4>
<ul>
<li>Prompts, orchestration code and API addresses were removed.</li>
<li>Code nodes fail on purpose if executed.</li>
<li>No credential is present in the repository.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitations</h4>
<ul>
<li>The JSON does not run as published.</li>
<li>Not importable as a ready workflow or template.</li>
<li>Models listed are the ones cited in the drawing, not a recommendation.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Blueprint project in development; this is an architecture map for study and reference.

<a id="en-license"></a>
### 📄 License

All rights reserved — see [`LICENSE`](LICENSE).

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Back to top](#top) · [🇧🇷 Ir para a versão em Português](#portugues)</p>

---

<a id="portugues"></a>

## 🇧🇷 Documentação em Português

> **Um mapa de como um pipeline multiagente longo se divide, não um fluxo para rodar.**

Este repositório documenta um blueprint de estudo para uma fábrica de software de dados no n8n. O JSON publicado mantém a topologia — **34 nós** e as ligações entre eles — com prompts, personas, JavaScript de orquestração, fórmula de custo e endereço de API removidos de propósito. É um mapa de orquestração para estudo e referência.

> [!IMPORTANT]
> **Projeto de blueprint / arquitetura.** O JSON publicado não executa por design: os nós de código foram trocados por trechos que falham se executados, e nenhuma API é chamada. Licença: **todos os direitos reservados**.

<p align="center">
  <kbd><a href="#pt-overview">🎯 Visão Geral</a></kbd>
  <kbd><a href="#pt-features">✨ O que dá para ver</a></kbd>
  <kbd><a href="#pt-architecture">🏗️ Arquitetura</a></kbd>
  <kbd><a href="#pt-install">🚀 Como inspecionar</a></kbd>
  <kbd><a href="#pt-limits">🛡️ Limites</a></kbd>
  <kbd><a href="#pt-license">📄 Licença</a></kbd>
</p>

<a id="pt-visão-geral"></a>
### 🎯 Visão Geral

<table>
<tr>
<td width="50%" valign="top">
<h4>Problema</h4>
<ul>
<li>Pipeline multiagente é difícil de enxergar como um desenho só.</li>
<li>Planejamento, execução, controle de custo e revisão costumam se misturar.</li>
<li>Publicar um fluxo funcionando exporia prompt e credencial.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Para quem é</h4>
<ul>
<li>Quem estuda orquestração no n8n e desenho multiagente.</li>
<li>Quem quer ver como separar intake, planejamento e revisão.</li>
<li>Quem procura referência de arquitetura, não template importável.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-o-que-dá-para-ver"></a>
### ✨ O que dá para ver

<table>
<tr>
<td width="50%" valign="top">
<h4>No repositório</h4>
<ul>
<li><code>workflow/multi_agent_software_factory_blueprint.json</code> com 34 nós e as ligações.</li>
<li><code>assets/workflow_part1_intake_planning.png</code> — intake e planejamento.</li>
<li><code>assets/workflow_part2_audit_delivery.png</code> — revisão e entrega.</li>
<li><code>assets/architecture_diagram.png</code> — arquitetura geral.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Exemplos ilustrativos</h4>
<ul>
<li><code>examples/sample_DELIVERY_REPORT.json</code></li>
<li><code>examples/sample_PROJECT_STATE.json</code></li>
<li><code>examples/sample_module_prompt.md</code></li>
<li>Conteúdo genérico, só para ilustrar o formato do relatório.</li>
</ul>
</td>
</tr>
</table>

<a id="pt-stack-tecnológica"></a>
### 🧰 Stack Tecnológica

| Camada | Tecnologia |
| --- | --- |
| Orquestração (desenho) | n8n |
| Papéis citados no desenho | `gpt-4.1`, `deepseek-chat` |
| Formato | Exportação JSON do workflow, diagramas PNG, Markdown |

<a id="pt-arquitetura-e-fluxos"></a>
### 🏗️ Arquitetura e Fluxos

```mermaid
flowchart TD
    F[Formulário / pedido] --> R[Intake]
    R --> P1[Planejamento 1]
    P1 --> P2[Planejamento 2]
    P2 --> L{Laço de tarefas}
    L --> S[Especialista<br/>dados · engenharia de dados · ML · automação · scraping · full stack]
    S --> L
    L --> B[Checagem de limite de custo]
    B --> R1[Revisão]
    R1 --> R2[Revisão de segurança]
    R2 --> FIX{Problema grave?}
    FIX -->|sim| C[Correção<br/>até 3 tentativas]
    C --> R1
    FIX -->|não| ZIP[(ZIP de entrega)]
```

```mermaid
flowchart LR
    W[JSON do blueprint<br/>34 nós] --> I[Imagens em assets]
    W --> E[Exemplos em examples]
    I --> A[Estudo de arquitetura]
    E --> A
```

<a id="pt-como-inspecionar"></a>
### 🚀 Como inspecionar

<details>
<summary><strong>Lendo o blueprint</strong></summary>

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science.git
cd n8n-multi-agent-software-factory-data-science
python -c "import json;d=json.load(open('workflow/multi_agent_software_factory_blueprint.json'));print(len(d['nodes']),'nós')"
```

Abra os PNG em `assets/` para ler o fluxo e inspecione o JSON para ver nome de nó e ligação.
</details>

<a id="pt-segurança-e-limitações"></a>
### 🛡️ Segurança e Limitações

<table>
<tr>
<td width="50%" valign="top">
<h4>Segurança</h4>
<ul>
<li>Prompt, código de orquestração e endereço de API foram removidos.</li>
<li>Nó de código falha de propósito se for executado.</li>
<li>Nenhuma credencial está no repositório.</li>
</ul>
</td>
<td width="50%" valign="top">
<h4>Limitações</h4>
<ul>
<li>O JSON não roda como está publicado.</li>
<li>Não é importável como fluxo pronto ou template.</li>
<li>Os modelos listados são os citados no desenho, não uma recomendação.</li>
</ul>
</td>
</tr>
</table>

> [!WARNING]
> Projeto de blueprint em desenvolvimento; este é um mapa de arquitetura para estudo e referência.

<a id="pt-licença"></a>
### 📄 Licença

Todos os direitos reservados — veja [`LICENSE`](LICENSE).

<p align="center">
  <a href="mailto:yohanvallier01@gmail.com">✉️ yohanvallier01@gmail.com</a> ·
  <a href="https://www.linkedin.com/in/yohan-vallier-895a342b7">💼 LinkedIn</a> ·
  <a href="https://yohanvallier.github.io/VALLIERFLUX/">🌐 Site</a>
</p>

<p align="center">[⬆️ Voltar ao topo](#top) · [🇺🇸 Switch to English](#english)</p>
