# Revisão de encerramento — portfólio e projetos

**Data:** 22/12/2026  
**Objetivo:** alinhar documentação pública, estudos de caso e estado conhecido dos projetos sem introduzir funcionalidades novas.

## Assistente de TI

- **Versão funcional:** 4.0.1.
- **Repositório principal:** privado, Costa-dias/Assistente-de-TI.
- **Produção:** https://assistente-de-ti.onrender.com/
- **Estado Render observado:** serviço principal Assistente-de-TI, branch main; deploy do código 4.0.1 concluído como live antes da revisão documental. Os commits de documentação desta rodada acionaram novos builds, cujo resultado deve ser conferido no painel.
- **Validação funcional:** usuário confirmou funcionamento no PC em 21/12/2026.
- **Apresentação pública:** https://github.com/Costa-dias/projeto-web-ti-apresentacao — README atualizado para a linha 4.0.1.
- **Portfólio:** card, estudo de caso e apresentação técnica atualizados para Captura Rápida, mini chat persistente e avisos internos para anotações pendentes.
- **Limite explícito:** Web Push com o PWA fechado não está ativo na 4.0.1.
- **Nota de infraestrutura:** render.yaml declara /health, mas a configuração consultada no serviço principal retornou health check vazio. Não foi alterada nesta revisão.
- **Homologação:** existe serviço separado assistente-ti-v4-homologacao, na branch feat/assistente-ti-v4.0-20261220, sem deploy automático. Não confundir com produção.

## Estado dos demais projetos

| Projeto | Versão/documentação conhecida | Estado de publicação observado | Revisão |
|---|---|---|---|
| FraudLens | README indica 1.5.1 | Site estático Render live com cabeçalhos básicos de segurança em 21/12; API tem serviço separado e último deploy observado em 14/12 | README recebeu nota de manutenção; sem bump funcional |
| HUB — Radar de Golpes | README indica 1.2.5; conteúdo editorial revisado em 16/12 | Cloudflare Worker é a URL pública. Serviço antigo do Render está suspenso pelo usuário e não foi reativado | README descreve alertas e limites; manutenção de segurança registrada |
| TurnoExtra | README indica 2.2.0 | Render estático live; regras para ignorar arquivos locais de ambiente/credenciais atualizadas em 21/12 | README atualizado |
| Dashboard Finanças | README indica 2.2.0 | Render estático live; regras para ignorar arquivos locais de ambiente/credenciais atualizadas em 21/12 | README atualizado |
| Honey Bee | README indica 2.0.2 | Render estático live; dependência transitiva semver fixada em 6.3.2 em 20/12 | README atualizado |
| Vitrine Imobiliária / Corretor | README indica 1.1.3; manutenção documental do backend FastAPI em 15/12 | Frontend Render observado live no deploy de 15/12; backend não foi alterado nesta revisão | README atualizado; nenhuma mudança funcional |
| ULTRON Lite | 2.0 alpha / RC4 1.0 conforme documentação do projeto | Projeto declarado em espera desde 21/11; sem serviço de produção associado | Mantido em espera; não reativado |

## Portfólio

- **Versão do site:** 2.1.1, conforme package.json, src/release.ts e RELEASES.md. A referência divergente 2.1.2 no README foi corrigida; nenhuma nova versão funcional foi inventada.
- **Projetos em destaque:** cinco cards públicos existentes foram preservados.
- **Estudos de caso:** texto do Assistente atualizado para a 4.0.1. Os registros de Honey Bee e Vitrine Imobiliária permanecem no arquivo de estudos, mas não foram adicionados aos cards nesta revisão.
- **Currículo e capturas:** não alterados; não foram inventados novos dados profissionais nem substituídas capturas reais.
- **Deploy:** o Render estático acompanha main com deploy automático. o build final da revisão documental foi concluído com status live em 22/12/2026.

## Preservação e escopo

- Nenhuma planilha, registro operacional, banco de dados, segredo, variável de ambiente ou configuração de autenticação foi alterada.
- Nenhum serviço foi suspenso, excluído, reativado ou reconfigurado.
- Nenhuma funcionalidade nova foi implementada nos projetos além da atualização de textos de apresentação e documentação.
- Manutenções de segurança já publicadas nos repositórios foram registradas como manutenção, sem confundi-las com novas versões funcionais.
- A revisão não equivale a uma nova auditoria completa de dependências ou a testes end-to-end de todos os aplicativos.

## Encerramento

A documentação principal do Assistente de TI e as referências do Portfólio agora descrevem a versão 4.0.1 e sua validação prática. Os demais projetos tiveram seus estados conhecidos e manutenções recentes registrados sem reabrir o desenvolvimento funcional.