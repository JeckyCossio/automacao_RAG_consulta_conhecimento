# Política de Segurança

## Credenciais e segredos

Nunca adicione ao repositório chaves de API, tokens de bots, cookies, senhas, arquivos `.env`, credenciais OAuth, cabeçalhos de autorização ou exports do n8n com credenciais vinculadas. Configure esses valores somente no gerenciador de credenciais da sua instância do n8n.

Antes de cada commit, revise arquivos e histórico em busca de segredos. Se um segredo for publicado, revogue-o imediatamente, gere outro e remova o valor do histórico; apenas apagar o arquivo em um commit posterior não é suficiente.

## Dados sensíveis

Não envie documentos internos reais, dados pessoais, históricos de execução, IDs de contas, URLs privadas ou conteúdo protegido. Use dados fictícios nos testes e aplique controles de retenção e acesso compatíveis com a LGPD.

## Relato de vulnerabilidades

Se o repositório tiver **Private vulnerability reporting** habilitado, use um GitHub Security Advisory privado. Caso contrário, abra uma issue sem incluir tokens, dados pessoais, detalhes exploráveis ou outras informações sensíveis e solicite um canal privado ao mantenedor.

Inclua no relato uma descrição do impacto, os passos mínimos para reprodução e a versão afetada.

## Escopo

Esta política cobre os workflows e a documentação deste repositório. A segurança das contas, das credenciais, da instância do n8n e dos serviços externos é responsabilidade de quem implanta o projeto.
