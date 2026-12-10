# 💬 Agente Conversacional WhatsApp + Supabase + GPT-4o — agente de atendimento e vendas em n8n com memória contextual e CRM

### n8n · GPT-4o-mini · LangChain · WhatsApp (EvolutionAPI) · Supabase · Redis · Trello · JavaScript

![plataforma](https://img.shields.io/badge/plataforma-n8n-4a5563) ![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

Projeto concluído como uma **prova de arquitetura e pesquisa aplicada em automação inteligente**, desenvolvido para explorar a integração entre **n8n, agentes conversacionais, WhatsApp, CRM, memória contextual, IA generativa e automação de marketing**.

O projeto faz parte de uma linha de experimentação voltada à construção de **workflows reutilizáveis para n8n, soluções SaaS e automações de marketing e vendas**, investigando como agentes de IA podem assumir etapas de atendimento, qualificação, relacionamento e conversão.

---

## Descrição / Contexto

Este projeto implementa um fluxo completo desenvolvido no **n8n**, conectando WhatsApp, Supabase, Redis, GPT-4o-mini, Trello e APIs externas para criar um agente conversacional orientado a contexto.

A arquitetura combina:

```mermaid
flowchart TB
    wa["WhatsApp"] --> hook["Webhook / API"]
    hook --> n8n["n8n"]
    subgraph crm["Lead + CRM"]
        sb["Supabase"]
        rd["Redis"]
        tr["Trello"]
    end
    n8n --> crm
    crm --> llm["LLM / GPT-4o-mini"]
    llm --> resp["Resposta contextual"]
    resp --> wa2["WhatsApp"]
```

O objetivo técnico é demonstrar como **automação, IA generativa, memória, CRM e lógica comercial** podem ser integrados em um único workflow.

---

## 🎯 Objetivo

O projeto foi desenvolvido para investigar aplicações de:

- Automação de processos comerciais;
- Agentes conversacionais;
- IA aplicada a marketing;
- Gestão automatizada de leads;
- Memória contextual;
- CRM integrado a workflows;
- Automação de SDR;
- Retenção e reativação de usuários;
- Construção de fluxos reutilizáveis para SaaS.

---

## ⚙️ Funcionalidades

#### Gestão de Leads

- Captura automática de leads;
- Criação de registros no Supabase;
- Consulta de informações;
- Atualização dos dados;
- Histórico de interações;
- Controle do estado do atendimento.

#### Controle de Interações

O workflow mantém uma contagem das interações do usuário e pode alternar para atendimento humano após atingir o limite configurado.

```mermaid
flowchart TB
    msg["Mensagem"] --> ident["Identificação do usuário"]
    ident --> lead["Consulta do lead"]
    lead --> cnt["Contagem de interações"]
    cnt --> lim{"Limite atingido?"}
    lim -->|"Não"| ia["Atendimento por IA"]
    lim -->|"Sim"| hum["Modo humano"]
```

#### Processamento de Mensagens

O sistema diferencia tipos de mensagens recebidas:

- Texto;
- Áudio;
- Imagem;
- Figurinha;
- Vídeo;
- Outros tipos suportados.

Também ignora mensagens enviadas pelo próprio bot, evitando processamento duplicado e possíveis loops.

#### Memória Conversacional

O **Redis** armazena e recupera o histórico recente das conversas.

```mermaid
flowchart TB
    n1["Mensagem atual"]
    n2["Redis"]
    n3["Histórico recente"]
    n4["Contexto"]
    n5["LLM"]
    n6["Resposta personalizada"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6
```

#### Geração de Respostas

O agente utiliza **GPT-4o-mini** para gerar respostas contextualizadas.

A construção da resposta pode considerar:

- Histórico recente;
- Dados do lead;
- Estado da interação;
- Persona;
- Regras comerciais;
- Objetivo da conversa;
- Links estratégicos.

A implementação também explora uma persona de comunicação personalizada para os fluxos de marketing.

#### Integrações

- Webhook;
- EvolutionAPI;
- Supabase;
- Redis;
- Trello;
- APIs REST externas.

#### Registro e Histórico

O sistema cria logs das interações no Supabase para:

- Histórico;
- Acompanhamento;
- Análise;
- Controle das conversas.

#### SDR

A integração com Trello permite registrar leads com **call agendada** e organizar etapas específicas do fluxo comercial.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    wa["WhatsApp"] --> hook["Webhook / API"]
    hook --> n8n["n8n<br/>Orquestração"]
    subgraph dados["Dados e CRM"]
        sb["Supabase<br/>CRM / Logs"]
        rd["Redis<br/>Memória"]
        tr["Trello<br/>SDR"]
    end
    n8n --> sb
    n8n --> rd
    n8n --> tr
    rd --> llm["GPT-4o-mini<br/>LLM / Persona"]
    llm --> resp["Resposta / Ação"]
    resp --> wa2["WhatsApp"]
```

---

## ⚙️ Funcionamento — Fluxo de Processamento

```mermaid
flowchart TB
    n1["1. Usuário envia mensagem"]
    n2["2. Webhook recebe o evento"]
    n3["3. n8n identifica o usuário"]
    n4["4. Filtra o tipo de mensagem"]
    n5["5. Verifica se a mensagem foi enviada pelo bot"]
    n6["6. Cria ou consulta o lead no Supabase"]
    n7["7. Recupera histórico no Redis"]
    n8["8. Verifica limite de interações"]
    n9["9. Monta contexto e persona"]
    n10["10. Envia contexto ao GPT-4o-mini"]
    n11["11. Gera resposta personalizada"]
    n12["12. Registra a interação"]
    n13["13. Executa ações comerciais"]
    n14["14. Envia resposta via API"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6 --> n7 --> n8 --> n9 --> n10 --> n11 --> n12 --> n13 --> n14
```

---

## 🛠️ Tecnologias

| Categoria | Tecnologias |
|---|---|
| Orquestração | **n8n** |
| Canal | **WhatsApp** |
| LLM | **GPT-4o-mini** |
| Framework | **LangChain** |
| Banco / CRM | **Supabase** |
| Memória | **Redis** |
| Automação Comercial | **Trello** |
| Integração | **Webhook / REST API** |
| Mensageria | **EvolutionAPI** |
| Desenvolvimento | **JavaScript Functions** |

---

## Arquitetura de Dados

O **Supabase** atua como camada de persistência e CRM para:

- Leads;
- Dados dos usuários;
- Histórico de conversas;
- Contadores;
- Flags de atendimento humano;
- Logs de interação.

O **Redis** é utilizado como camada de memória contextual de curto prazo.

---

## Integração com Trello

O Trello funciona como uma camada adicional do fluxo comercial para:

- Registrar leads;
- Marcar calls agendadas;
- Organizar etapas do atendimento;
- Apoiar fluxos de SDR.

---

## 🚀 Aplicações — Casos de Uso

#### Funil de Vendas Automatizado

Captura, qualificação, relacionamento e encaminhamento de leads.

#### SDR com Agente de IA

Uso de IA para executar etapas iniciais do processo comercial.

#### Marketing Conversacional

Personalização de mensagens e interações com base em contexto e persona.

#### Retenção e Reativação

Uso do histórico recente para gerar abordagens personalizadas.

#### SaaS

A arquitetura serve como base experimental para criação de produtos e serviços SaaS baseados em:

- Automação;
- Agentes de IA;
- CRM;
- Comunicação;
- Marketing.

#### Personas de Marketing

O fluxo pode ser adaptado para diferentes personas e estratégias de comunicação, incluindo contextos mais ousados ou provocativos, conforme o produto e o público-alvo.

---

## 🔬 Linha de Pesquisa — n8n, SaaS e Marketing

Este projeto faz parte de uma linha contínua de **Pesquisa e Desenvolvimento em automação inteligente**, com foco especial em:

```text
n8n
 +
IA Generativa
 +
Agentes Conversacionais
 +
CRM
 +
WhatsApp
 +
Marketing
 +
SaaS
```

A pesquisa explora como workflows construídos em n8n podem evoluir de automações pontuais para **infraestruturas reutilizáveis de agentes de IA, produtos SaaS e sistemas de automação comercial**.

A intenção é investigar arquiteturas capazes de combinar:

```mermaid
flowchart LR
    n1["Dados"]
    n2["Contexto"]
    n3["IA"]
    n4["Decisão"]
    n5["Automação"]
    n6["Ação"]
    n1 --> n2 --> n3 --> n4 --> n5 --> n6
```

---

## O que este projeto demonstra

- Desenvolvimento de agentes conversacionais;
- Orquestração de workflows com n8n;
- Integração de IA generativa;
- Integração entre WhatsApp e CRM;
- Uso de Redis para memória contextual;
- Gestão automatizada de leads;
- Automação de processos comerciais;
- Integração com APIs REST;
- Personalização baseada em contexto;
- Prompt Engineering;
- Integração com ferramentas SaaS;
- Automação de SDR;
- Marketing conversacional;
- Arquitetura orientada a workflows;
- Pesquisa aplicada em AI Automation.

---

## 🖼️ Evidências

<p align="center">
<a href="Agente%20Whats.jpg"><img src="Agente%20Whats.jpg" width="100%"></a>
<br><sub>Captura do workflow do agente no n8n versionada no repositório.</sub>
</p>

---

## ▶️ Como rodar localmente

Os workflows (.json) são mantidos privados por decisão do autor; este README documenta a arquitetura, o funcionamento e as evidências. Para reproduzir, é preciso uma instância do n8n e credenciais próprias de EvolutionAPI (WhatsApp), Supabase, Redis, Trello e OpenAI, montando os nós conforme o Fluxo de Processamento descrito acima.

---

## 📁 Estrutura do repositório

```text
Agente-Conversacional/
├── Agente Whats.jpg   # captura do workflow no n8n
└── README.md
```

---

## ⚠️ Limitações

- O fluxo depende das APIs e serviços externos utilizados;
- O comportamento da geração de respostas depende do modelo LLM;
- A qualidade do contexto depende das informações recuperadas;
- As regras comerciais são específicas da implementação;
- A arquitetura não representa uma plataforma SaaS comercial completa;
- A disponibilidade do workflow depende da infraestrutura de n8n e das integrações externas.

---

## 🗺️ Roadmap

**F0 — Workflow conversacional** ✅ Concluída — WhatsApp → n8n → Supabase/Redis/Trello → GPT-4o-mini → resposta, conforme descrito acima.

**F1 — Melhorias futuras** ⏳ Planejada — itens abaixo, nenhum implementado nesta versão.

### 🔮 Melhorias Futuras

- Arquitetura multi-tenant;
- Dashboard SaaS;
- Analytics de conversação;
- Lead scoring automático;
- Roteamento inteligente de leads;
- Agentes especializados por etapa do funil;
- Memória de longo prazo;
- A/B testing de prompts;
- Avaliação automática das respostas;
- Observabilidade dos workflows;
- LLM routing;
- Integração com múltiplos CRMs;
- Billing e gerenciamento de planos SaaS;
- Integração com novos canais de comunicação;
- Automação mais avançada de retenção e reativação.

---

## Status

🔵 **Pesquisa / P&D — Projeto experimental de pesquisa aplicada**

O fluxo está concluído em sua versão atual e documentado como parte de uma linha de pesquisa aplicada em **n8n, IA conversacional, automação comercial, marketing e SaaS**.

O projeto permanece como base para novos experimentos, integrações e evolução de arquiteturas de **Agentic AI + Automation**, com possibilidade de reutilização de seus componentes em novos produtos, workflows e experimentos de SaaS.

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE).
