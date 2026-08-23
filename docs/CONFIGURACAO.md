# Configuração

Este guia prepara os dois workflows para uso em uma instância própria do n8n. Nenhuma credencial real acompanha o projeto.
Configurações como modelo de IA, configurações do pinecone, uso do telegram como plataforma de mensagens podem ser alteradas, mas aqui eu mostro como configurar os fluxos exatamente igual as imagens.

## 1. Pré-requisitos

- Uma instância atual do n8n.
- Dois bots do Telegram criados pelo BotFather. Use bots diferentes se os dois triggers permanecerem ativos ao mesmo tempo.
- Uma conta e um índice no Pinecone.
- Uma credencial da API da OpenAI.
- Uma credencial da API do Google Gemini.
- Uma conta Google com acesso ao Google Drive.

## 2. Importar os workflows

No n8n, use **Import from File** em dois workflows diferentes e importe :

1. `workflow/alimentacao-base-rag-n8n.json`
2. `workflow/consulta-conhecimento-n8n.json`

## 3. Preparar o Pinecone

1. Crie um índice no Pinecone.
2. Defina a dimensão compatível com o modelo selecionado no nó `Embeddings OpenAI` (no caso do modelo text-embedding-3-small seriam 1536).
3. Use exatamente o mesmo modelo de embeddings nos dois workflows.
4. Crie uma credencial `Pinecone API` no n8n.
5. Nos nós `Pinecone Vector Store` e `Conhecimento RAG`, substitua `YOUR_PINECONE_INDEX` pelo nome real do mesmo índice.

Se a dimensão do índice não corresponder à saída do modelo de embeddings, a inserção ou a consulta falhará.

## 4. Configurar o Telegram

1. Crie um bot para alimentação da base e outro para consultas.
2. No n8n, crie uma credencial `Telegram API` para cada token recebido do BotFather.
3. No workflow de alimentação, associe a credencial aos nós:
   - `Recebe Mensagem`
   - `Baixar Imagem`
   - `Baixar Arquivo`
   - `Mensagem de Sucesso`
4. No workflow de consulta, associe a outra credencial aos nós:
   - `Telegram Trigger`
   - `Send a text message`

Não coloque tokens diretamente em parâmetros, documentação ou commits.

## 5. Configurar o Google Drive

1. Crie uma pasta destinada aos arquivos recebidos.
2. Copie somente o ID da pasta exibido na URL do Google Drive.
3. Crie uma credencial `Google Drive OAuth2 API` no n8n.
4. Nos nós `Enviar Arquivo`, `Enviar Arquivo1` e `Upload file`, selecione a credencial.
5. Substitua `YOUR_GOOGLE_DRIVE_FOLDER_ID` pelo ID da pasta ou selecione a pasta novamente pela interface do n8n.

O Google Drive funciona como arquivo dos conteúdos recebidos; o mecanismo de busca semântica continua sendo o Pinecone.

## 6. Configurar OpenAI e Gemini

1. Crie a credencial `OpenAI API` no n8n.
2. Associe-a aos dois nós `Embeddings OpenAI` e ao nó `OpenAI Chat Model`.
3. Confirme que o modelo de chat selecionado está disponível na sua conta.
4. Crie a credencial `Google Gemini (PaLM) API` no n8n.
5. Associe-a ao nó `Google Gemini Chat Model`.
6. Confirme que o modelo multimodal selecionado está disponível na sua região e conta.

## 7. Testar a alimentação

Execute manualmente o workflow `Agente RAG Nexora` e, pelo bot correspondente:

1. Envie uma mensagem de texto curta.
2. Envie um PDF ou arquivo de texto sem dados sensíveis.
3. Envie uma imagem contendo texto legível.
4. Confirme a mensagem de sucesso.
5. Verifique se os arquivos chegaram à pasta do Drive.
6. Verifique no Pinecone se a quantidade de vetores aumentou.

## 8. Testar a consulta

1. Execute manualmente o workflow `Agente Nexora`.
2. Pergunte algo que esteja explícito no conteúdo de teste.
3. Confirme que o nó `Conhecimento RAG` foi executado.
4. Compare a resposta com o documento original.
5. Faça uma pergunta ausente da base e confirme que o agente informa que não encontrou a informação.

## 9. Ativar

Depois dos testes:

1. Ative primeiro o workflow de alimentação.
2. Ative o workflow de consulta.
3. Monitore as primeiras execuções e os custos das APIs.

Para produção, adicione controles de acesso, tratamento de falhas e auditoria.