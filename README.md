# Sistema RAG de Políticas Internas com n8n

Automação em dois workflows do n8n para alimentar e consultar uma base de conhecimento corporativa. Documentos, textos e imagens chegam pelo Telegram, são processados e indexados no Pinecone. Um segundo bot consulta essa base antes de responder dúvidas dos funcionários.

O projeto demonstra como manter conhecimento interno pesquisável sem enviar toda a documentação ao modelo em cada pergunta: o RAG recupera apenas os trechos mais relevantes da base e os fornece ao agente como contexto.

## Demonstração

![Demonstração do sistema RAG](images/demo.gif)

## Visão geral dos workflows

![Workflows de alimentação e consulta](images/workflow-overview.png)

## Funcionalidades

- Recebe texto, documento ou imagem pelo Telegram.
- Identifica automaticamente o tipo de conteúdo recebido.
- Arquiva os conteúdos de entrada em uma pasta do Google Drive.
- Extrai texto de imagens com um agente multimodal baseado no Google Gemini.
- Divide documentos em trechos e gera embeddings com OpenAI.
- Insere os vetores no Pinecone.
- Recupera até cinco trechos relevantes para cada pergunta.
- Obriga o agente de consulta a usar a ferramenta `Conhecimento RAG` antes de responder.
- Mantém uma janela de memória de até 50 mensagens por conversa.
- Envia a resposta e as confirmações de processamento pelo Telegram.

## Como funciona

### 1. Alimentação da base

1. O workflow `Agente RAG Nexora` recebe uma mensagem do Telegram.
2. O nó de decisão separa o fluxo em texto, arquivo ou imagem.
3. Textos são convertidos em arquivo; documentos e imagens são baixados do Telegram.
4. Uma cópia do conteúdo é enviada ao Google Drive.
5. Imagens passam por um agente Gemini que transcreve o texto visível.
6. O `Default Data Loader` lê o conteúdo e o `Recursive Character Text Splitter` cria os trechos.
7. A OpenAI gera os embeddings e o Pinecone armazena os vetores.
8. O bot confirma o processamento no Telegram.

### 2. Consulta do conhecimento

1. O workflow `Agente Nexora` recebe a pergunta de um funcionário.
2. O agente consulta obrigatoriamente a ferramenta `Conhecimento RAG`.
3. O Pinecone retorna os cinco trechos mais relevantes.
4. O modelo OpenAI gera uma resposta baseada no material recuperado.
5. O bot envia a resposta ao usuário pelo Telegram.

## Arquitetura

```mermaid
flowchart TD
    A[Telegram: conteúdo] --> B{Texto, arquivo ou imagem?}
    B --> C[Preparação e arquivo no Drive]
    C --> D[Loader, divisão e embeddings]
    D --> E[(Pinecone)]
    F[Telegram: pergunta] --> G[Agente de consulta]
    G --> E
    E --> G
    G --> H[Resposta no Telegram]
```

## Tecnologias

| Tecnologia | Uso no projeto |
|---|---|
| n8n | Orquestração dos dois workflows |
| Telegram Bot API | Entrada de conteúdo, perguntas e respostas |
| Google Drive | Arquivamento dos conteúdos recebidos |
| Pinecone | Armazenamento e recuperação vetorial |
| OpenAI Embeddings | Vetorização dos trechos de documentos |
| OpenAI Chat Model | Geração das respostas do agente de consulta |
| Google Gemini | Extração de texto das imagens |
| LangChain nodes do n8n | Agente, memória, loader e text splitter |

## Configuração

Os arquivos públicos não contêm credenciais nem IDs vinculados a contas. Antes de importar, crie suas credenciais no n8n e substitua:

- `YOUR_PINECONE_INDEX`
- `YOUR_GOOGLE_DRIVE_FOLDER_ID`

O passo a passo completo está em [docs/CONFIGURACAO.md](docs/CONFIGURACAO.md).

## Estrutura do projeto

```text
.
├── README.md
├── LICENSE
├── .gitignore
├── CHANGELOG.md
├── SECURITY.md
├── workflow/
│   ├── alimentacao-base-rag-n8n.json
│   └── consulta-conhecimento-n8n.json
├── images/
│   ├── workflow-overview.png
│   └── demo.gif
└── docs/
    └── CONFIGURACAO.md
```

## Segurança e privacidade

- Credenciais, webhooks, IDs de instância e IDs privados não são publicados.
- Os workflows importados exigem que cada usuário configure suas próprias credenciais e recursos.
- Não envie políticas confidenciais, dados pessoais ou segredos para uma implantação sem controle de acesso.
- Antes do uso em produção, defina retenção, autorização, registro de acesso e tratamento de dados conforme a LGPD e as regras da organização.
- Consulte também [SECURITY.md](SECURITY.md).

## Limitações atuais

- Os bots não implementam autorização por usuário ou grupo do Telegram.
- Não há tratamento dedicado de falhas, repetição automática ou fila de processamento.
- Não há deduplicação, versionamento ou remoção de documentos já indexados.
- Todos os conteúdos usam o mesmo índice, sem namespaces ou filtros de metadados.
- O suporte a formatos depende do `Default Data Loader` disponível na versão do n8n.
- A memória do agente é um buffer simples e não é uma memória persistente de longo prazo.
- O fluxo de imagem espera uma das resoluções fornecidas pelo Telegram antes de executar a extração multimodal.

## Melhorias futuras

- Restringir os bots a usuários autorizados.
- Adicionar fila, tratamento de erro, retentativas e alertas operacionais.
- Registrar a origem, a versão e a data de cada documento nos metadados do vetor.
- Implementar deduplicação e reindexação controlada.
- Separar áreas da empresa com namespaces e filtros de acesso.
- Exibir as fontes utilizadas na resposta.
- Adicionar uma etapa de confirmação antes de indexar conteúdo.

## Licença

Distribuído sob a licença MIT. Consulte [LICENSE](LICENSE).
