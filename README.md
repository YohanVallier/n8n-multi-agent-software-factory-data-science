# n8n Software Factory — Data Science Blueprint

Blueprint de arquitetura de um fluxo multiagente no n8n para trabalho de dados.

Este repositório é um **projeto de arquitetura**: mostra como um pedido entra, é planejado, repartido em tarefas, revisado e corrigido com limite de repetição. Não é template importável nem serviço pronto — o JSON publicado não executa por design.

## O que já funciona hoje

- `workflow/multi_agent_software_factory_blueprint.json` guarda a topologia de **34 nós** e as ligações entre eles.
- Encadeamento do desenho: um formulário entra com um pedido, duas etapas planejam, um laço reparte tarefas, um limite de gasto em dólar interrompe se estourar, duas revisões rodam em paralelo e, se algo grave aparecer, uma etapa de correção tenta de novo até três vezes; no fim, o desenho previa um ZIP.
- Papéis mapeados no desenho original, como referência de estudo:

  | Etapa | Papel no desenho |
  | --- | --- |
  | Requisitos | Transformar o pedido em critérios |
  | Arquitetura | Quebrar em tarefas |
  | Especialista | Gerar arquivos da tarefa |
  | Montagem | Juntar os arquivos |
  | Revisão | Olhar código |
  | Segurança | Olhar segredo e injeção |
  | Correção | Propor ajuste |
  | Documentação | Escrever texto de uso |
  | Validação | Conferir o checklist |

- Imagens do canvas e diagrama em `assets/`:

  - `assets/workflow_part1_intake_planning.png`
  - `assets/workflow_part2_audit_delivery.png`
  - `assets/architecture_diagram.png`

## Stack

n8n, JSON de workflow e diagramas de arquitetura.

## Como rodar

Não há execução. Para estudar o desenho:

```bash
git clone https://github.com/YohanVallier/n8n-multi-agent-software-factory-data-science.git
cd n8n-multi-agent-software-factory-data-science
ls workflow assets examples
```

Abra o JSON no editor e as imagens de `assets/` para acompanhar o canvas. Prompts, personas, JavaScript de orquestração, fórmulas de custo e endereços de API foram removidos de propósito; os nós de código falham se alguém tentar executar. Os JSON em `examples/` são ilustração de formato, com dado genérico.

## Como isso se aplica ao seu caso

| Se o seu caso é | O que aproveitar |
| --- | --- |
| Desenhar um fluxo de automação com várias etapas | Divisão entre intake, planejamento, execução e revisão |
| Controlar custo de execução | O limite de gasto que interrompe o fluxo |
| Definir revisão após geração automática | Revisão em paralelo e laço de correção limitado |
| Mostrar arquitetura para um cliente | As imagens e o grafo como material de conversa |

O que está aqui é o mapa. Implementar o fluxo em uma conta n8n real é escopo separado, com credenciais próprias.

## Limites e estado atual

- Projeto demonstrável em desenvolvimento, sem cliente real até o momento.
- Sem métrica de negócio para citar.
- **O JSON publicado não executa**: prompts, personas, JavaScript de orquestração, fórmulas de custo e endereços de API foram removidos, e os nós de código falham de propósito.
- Não é template para importar em produção. Para ver código que roda hoje, use [AutomatedDataPipeline](https://github.com/YohanVallier/AutomatedDataPipeline) e [DataForge](https://github.com/YohanVallier/DataForge).
- Modelos citados no desenho original (`gpt-4.1`, `deepseek-chat`) são referência histórica do estudo, não dependência deste repositório.

## Contato

- E-mail: yohanvallier01@gmail.com
- LinkedIn: https://www.linkedin.com/in/yohan-vallier-895a342b7
- Site: https://yohanvallier.github.io/VALLIERFLUX/

Licença: todos os direitos reservados (`LICENSE`).
