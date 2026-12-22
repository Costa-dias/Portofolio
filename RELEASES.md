## Revisão documental — 22/12/2026 (sem alteração de versão)

- Corrigida a referência do README para refletir a versão 2.1.1 já registrada em package.json e src/release.ts.
- Atualizados o card, o estudo de caso e a apresentação do Assistente de TI para a versão 4.0.1, publicada e validada no PC em 21/12/2026.
- Registrada a revisão de encerramento dos projetos em docs/REVISAO_ENCERRAMENTO_2026-12-22.md.
- Sem alteração funcional do portfólio, de currículo ou de capturas reais.

## 2.1.1 — 07/11/2026

- Padroniza Assistente, FraudLens, TurnoExtra, Dashboard e HUB: problema, participação, decisão e evidências.
- Explicita o apoio de IA e preserva informações privadas.
- Alinha cargo e períodos da trajetória ao currículo público.
- Mantém Honey Bee, Corretor e ULTRON fora desta revisão.

## 2.1.0 — 07/11/2026

- Adiciona seção Currículo e download de PDF público, sem telefone ou seção de objetivo profissional.
- Contato público por e-mail.
- Atualiza a captura do FraudLens para 1.4.2.

## 2.0.4 — 07/11/2026

- Substitui a ilustração do Assistente por captura da interface original.
- Enquadramento exclui contato da conta e relatos de OS; não altera o aplicativo.

# Atualização 2.0.3 — 06/11/2026

Apresentação do Assistente atualizada com ilustração de dados fictícios.

Dados existentes, formatos de backup e credenciais preservados. Alterações nesta rodada: apresentação e consulta; sem migração automática de dados.

# Versão do produto

**Versão 2.0.2 · atualizado em 31/10/2026**

## Marco atual

Reformulação da apresentação, navegação e identidade visual, com estudos de caso e demonstrações interativas dos projetos.

Esta numeração consolida o estado atual após revisão do código e do histórico. Não é uma alegação de que todas as versões intermediárias tenham sido publicadas formalmente. A identificação por calendário adicionada anteriormente foi substituída por versão do produto e data separadas.

## Evidências no histórico

- `cbf7a9e29`
- `16faa2701`
- `2aa98ddd4`

Os marcos acima foram conferidos com os arquivos alterados e a implementação atual; quantidade de commits, versões de React/Vite e o campo genérico 0.0.0 não determinam a versão do produto.

## Política daqui em diante

- MAJOR: nova geração do produto, com reformulação substancial dos fluxos ou da arquitetura, ou incompatibilidades.
- MINOR: funcionalidades adicionais na mesma geração.
- PATCH: correções sem nova funcionalidade relevante.
- A versão do produto é independente do formato de backup, banco de dados e contrato da API. Este marco não modifica esses formatos.

Em cada publicação, manter alinhados `package.json`, o lockfile quando aplicável, a fonte usada pelo rodapé, este documento e o README. Atualizar a data somente quando houver publicação.

A fonte do rodapé é `src/release.ts`. Ela é incorporada ao build; uma aba antiga continua mostrando a versão do código carregado, sem consultar uma versão mais recente pela rede.

## Manutenção 2.0.1 — 30/10/2026

Manutenção de ferramentas de CSS, análise de código e dependências compatíveis.

Detalhes técnicos e validação em `docs/ATUALIZACOES_2026-10-30.md`.

## Manutenção 2.0.2 — 31/10/2026

Minimatch 10.2.6 → 11.0.1 apenas na cadeia de @typescript-eslint/typescript-estree. A versão 3.1.5 das ferramentas de lint permanece para preservar sua API. Veja docs/SECURITY_REVIEW_2026-10-31.md para validação e pendências.
