# Amor de Lar — Assistente de atendimento com IA

Projeto acadêmico de Engenharia de Software desenvolvido em 2026 para explorar automação de atendimento comercial via WhatsApp usando **n8n, OpenAI, Evolution API e PostgreSQL**.

O objetivo é reduzir o atendimento repetitivo, permitir que o cliente pesquise o catálogo e consulte a disponibilidade de produtos, mantendo o vendedor humano responsável pela finalização da compra.

## O que o workflow demonstra

- Recepção e normalização de webhooks do WhatsApp.
- Agrupamento de mensagens consecutivas antes de chamar a IA.
- Agente conversacional com memória persistente em PostgreSQL.
- Ferramentas de pesquisa no catálogo e consulta de estoque.
- Carrinho de interesse no contexto da conversa e resumo do pedido.
- Pausa do bot ao transferir para um vendedor e reativação manual.
- Registro de respostas e remoção das mensagens pendentes.

## Arquitetura

```mermaid
flowchart TD
    A[WhatsApp] --> B[Evolution API]
    B --> C[Webhook n8n]
    C --> D[Normalização e controle de atendimento]
    D --> E[Agrupamento de mensagens]
    E --> F[Agente OpenAI]
    F <--> G[(Memória PostgreSQL)]
    F <--> H[(Catálogo e estoque)]
    F --> I{Atendimento humano?}
    I -->|Sim| J[Pausar IA e encaminhar]
    I -->|Não| K[Preparar resposta]
    J --> K
    K --> L[Evolution API]
    L --> A
```

## Como explorar o projeto

O arquivo `workflows/amor-de-lar-demo.json` contém a versão histórica do workflow (32 nós), sanitizada e desativada por padrão. Pode ser importado no n8n para inspecionar a estrutura, as regras, a integração e as consultas.

1. Em uma instância local e isolada do n8n, importe o JSON.
2. Selecione credenciais próprias de OpenAI e PostgreSQL nos nós correspondentes.
3. Configure um banco de teste com as tabelas operacionais `pending_messages`, `bot_sent_messages` e `atendimento_status` e as fontes de catálogo `catalogo_produtos`, `estoque` e `produtos`, conforme as consultas do workflow.
4. Escolha um modelo de IA disponível na sua conta e configure uma instância de teste da Evolution API. Substitua somente os placeholders de URL/credencial para testes autorizados.
5. Use payloads e produtos fictícios. Não conecte uma conta real nem ative o workflow como está.

## Escopo e melhorias

Este repositório é uma apresentação técnica do projeto acadêmico, não um sistema pronto para produção. A exportação preserva a arquitetura e os nós do protótipo, mas remove credenciais, identificadores internos, exemplos comerciais e configurações privadas. O prompt foi adaptado para uma loja fictícia. A versão pública não inclui banco de dados comercial nem histórico de clientes.

Antes de uma implantação real, é necessário parametrizar as consultas SQL, validar e autenticar os webhooks, tratar concorrência e idempotência, implementar monitoramento e testar todos os caminhos de atendimento. Este é um ponto de partida para evolução e estudo.

**Tecnologias:** n8n · OpenAI API · Evolution API · PostgreSQL · Docker · Redis (infraestrutura).

