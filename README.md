# Fábrica de estudo no n8n — dados

Desenho de um fluxo no n8n com várias etapas de modelo de linguagem, guardado para eu estudar automação.

**Status:** em desenvolvimento, como estudo.  
**Quem faz:** Yohan Vallier, desenvolvedor full stack iniciante (front-end e back-end). Montei este material com o Cursor.  
**Cliente:** nenhum. Não há licenciamento, não há entrega para terceiros e o arquivo publicado não executa.

Isto é exploração da frente de automação. A frente em que eu estou concentrado de verdade é outra: planilha e Python, em [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline) e [DataForge](https://github.com/YohanVallier/DataForge).

## O que dá para ver

O arquivo `workflow/multi_agent_software_factory_blueprint.json` guarda a topologia de **34 nós** e as ligações entre eles. Dá para abrir e olhar o desenho. Os prompts, as personas, o JavaScript de orquestração, as fórmulas de custo e os endereços de API foram tirados. Os nós de código foram trocados por trechos que falham se alguém tentar executar. Os JSON em `examples/` são ilustração de formato, com dado genérico.

As imagens em `assets/` mostram o canvas e um diagrama do fluxo que eu estava estudando:

- `assets/workflow_part1_intake_planning.png`
- `assets/workflow_part2_audit_delivery.png`
- `assets/architecture_diagram.png`

## O que o desenho tentava encadear

A ideia de estudo era: um formulário entra com um pedido, duas etapas planejam, um laço reparte tarefas, um limite de gasto em dólar interrompe se estourar, duas revisões rodam em paralelo e, se algo grave aparecer, uma etapa de correção tenta de novo até três vezes. No fim, o desenho previa um ZIP.

Eu consigo descrever essa sequência. Eu não opero essa fábrica para outras pessoas, e a cópia deste GitHub não chama modelo nenhum.

Papéis que estavam no desenho, só como mapa de estudo:

| Etapa | Modelo que o desenho citava | Intenção no estudo |
| --- | --- | --- |
| Requisitos | `gpt-4.1` | Transformar o pedido em critérios |
| Arquitetura | `gpt-4.1` | Quebrar em tarefas |
| Especialista | `deepseek-chat` | Gerar arquivos da tarefa |
| Montagem | `deepseek-chat` | Juntar os arquivos |
| Revisão | `gpt-4.1` | Olhar código |
| Segurança | `gpt-4.1` | Olhar segredo e injeção |
| Correção | `deepseek-chat` | Propor ajuste |
| Documentação | `gpt-4.1` | Escrever texto de uso |
| Validação | `gpt-4.1` | Conferir o checklist |

Seis rótulos de especialista apareciam no roteador: dados, engenharia de dados, ML, automação, scraping e full stack. Essa lista é do desenho. Ela é maior do que o que eu sei fazer hoje, mesmo sendo desenvolvedor full stack iniciante.

## Como tratar este repositório

Não importe o JSON esperando um fluxo pronto. Para estudar, olhe as imagens e o grafo. Para ver código que roda hoje, use os repositórios de planilha e de Python.

Licença do repositório: todos os direitos reservados (`LICENSE`). O blueprint continua sem os prompts de propósito.

## Mapa do meu estudo

| Repositório | Função agora |
| --- | --- |
| [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline) | Frente principal: juntar planilhas de vendas e estoque em um Excel |
| [DataForge](https://github.com/YohanVallier/DataForge) | Frente principal: praticar limpeza, ETL e um modelo simples |
| [BeaconOps](https://github.com/YohanVallier/BeaconOps) | Exploração: verificar se uma API responde |
| [Fábrica n8n de dados](https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science) | Este repositório. Exploração. O JSON publicado não executa |
| [Fábrica n8n full stack](https://github.com/YohanVallier/n8n-multi-agent-fullstack-factory) | Desenho de fluxo multiagente full stack. O JSON publicado não executa |
| [VALLIERFLUX](https://github.com/YohanVallier/VALLIERFLUX) | Site de estudo |
| [freelance_hunter](https://github.com/YohanVallier/freelance_hunter) | Ferramenta pessoal: guardar só o que eu declarar |
| [linux-terminal-vim-setup](https://github.com/YohanVallier/linux-terminal-vim-setup) | Ambiente de terminal para estudar no Ubuntu |

## English summary

A non-runnable n8n study blueprint. The published JSON keeps 34 nodes and their links, with prompts and code removed on purpose. Yohan Vallier is a beginner using Cursor. This is not a product and not for license. The active study focus is spreadsheet cleanup and small Python automation, in the other repositories linked above.
