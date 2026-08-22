# Changelog

Todas as alterações relevantes deste projeto serão documentadas neste arquivo.

## [1.0.0] - 2026-08-22

### Adicionado

- Workflow de alimentação da base RAG por texto, documento e imagem recebidos no Telegram.
- Arquivamento dos conteúdos recebidos no Google Drive.
- Extração de texto de imagens com Google Gemini.
- Divisão de documentos, geração de embeddings OpenAI e indexação no Pinecone.
- Workflow de consulta com agente OpenAI, memória de conversa e recuperação obrigatória no Pinecone.
- Respostas e confirmações pelo Telegram.
- Documentação de instalação, segurança e limitações.
- Demonstração em GIF e imagem geral dos workflows.

### Segurança

- Removidas referências a credenciais, webhooks, IDs de instância e recursos privados.
- Adicionados placeholders para o índice Pinecone e a pasta do Google Drive.
