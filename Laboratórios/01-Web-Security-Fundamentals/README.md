# HTTP Analysis — Web Security Fundamentals

## 1. Objetivo

Compreender o funcionamento das requisições e respostas HTTP e identificar cabeçalhos importantes para a segurança de aplicações web.

## 2. Ambiente utilizado

- Sistema operacional: Ubuntu Linux
    
- Navegador: Mozilla Firefox
    
- Ferramenta: Firefox Developer Tools — Network
    
- Alvo: Example Domain (ambiente público de demonstração)
    

## 3. Informações observadas

|Elemento|Resultado|
|---|---|
|Request Method|GET|
|Status Code|304|
|X-Content-Type-Options|nosniff|
|Cache-Control|public, max-age=3600|

## 4. Análise técnica

**GET:** método HTTP utilizado pelo navegador para solicitar informações ao servidor.

**304 Not Modified:** indica que o recurso não foi modificado desde a versão armazenada em cache e pode ser reutilizado pelo navegador.

**X-Content-Type-Options: nosniff:** orienta o navegador a não tentar inferir o tipo de conteúdo, respeitando o tipo declarado pelo servidor.

**Cache-Control: public, max-age=3600:** permite que a resposta seja armazenada em caches compartilhados por até 3600 segundos (uma hora).

## 5. Análise de segurança

Uma política de cache público pode ser adequada para conteúdos públicos.

Entretanto, respostas contendo informações pessoais ou dados de usuários autenticados exigem cuidados adicionais.

Uma configuração inadequada pode contribuir para a exposição de informações sensíveis.

O cabeçalho, isoladamente, não comprova a existência de uma vulnerabilidade.

## 6. Conclusão

O laboratório permitiu compreender como analisar requisições HTTP, interpretar códigos de status e identificar cabeçalhos relacionados à segurança e ao armazenamento em cache.

**Resultado:** laboratório educacional concluído. Nenhuma vulnerabilidade foi identificada.

![HTTP Analysis Evidence](evidencias/01-http-analysis.png)
