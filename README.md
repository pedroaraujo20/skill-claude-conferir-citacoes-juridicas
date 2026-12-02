# Conferir Citações Jurídicas: skill grátis para o Claude

**Skill em português que audita textos jurídicos e aponta jurisprudência, súmulas e artigos de lei possivelmente inventados por IA.**

Cole uma peça, um parecer ou uma resposta do ChatGPT, Gemini ou Claude. A skill devolve um relatório com cada citação classificada por risco e onde conferir no site oficial.

| # | Citação | Risco | Por quê | Como conferir |
|---|---|---|---|---|
| 1 | REsp 1.987.654/SP, Rel. Min. Carlos Alberto Mendes, j. 14/09/2025 | 🔴 | Relator não reconhecido no STJ; data caiu num domingo | stj.jus.br → Consulta processual |
| 2 | Súmula 987 do STJ | 🔴 | Numeração acima das súmulas existentes | stj.jus.br → Súmulas |
| 3 | art. 1.092 do Código Civil | 🟡 | Numeração do CC/1916 (revogado); no CC/2002 é o art. 476 | planalto.gov.br |
| 4 | art. 5º, XXXV, da CF | 🟢 | Dispositivo conhecido, conteúdo correto | planalto.gov.br |

*(trecho de um teste real, com erros plantados de propósito: veja [`exemplos/`](exemplos/))*

## O que ela verifica

- Julgados (número CNJ, tribunal, relator, data, órgão julgador)
- Súmulas, súmulas vinculantes, temas repetitivos e de repercussão geral
- Artigos de lei, inclusive de leis revogadas citadas como vigentes
- Trechos "literais" entre aspas atribuídos a tribunais
- Doutrina com autor e página

Ela **nunca inventa uma citação para substituir a suspeita**. Ela deixa um espaço reservado com os termos de pesquisa. Se o Claude tiver busca na web ativada, ela tenta confirmar cada item na fonte oficial e mostra o link.

## Como instalar (2 minutos)

1. Baixe [`conferir-citacoes-juridicas.zip`](conferir-citacoes-juridicas.zip).
2. No Claude (claude.ai ou app), vá em **Customize > Skills > + > Create skill > Upload a skill** e envie o .zip.
3. Em qualquer conversa, cole o texto e peça: *"confira as citações deste texto"*.

Funciona nos planos Free, Pro e Max do Claude e no Claude Code (copie a pasta para `~/.claude/skills/`).

## Quer que o Claude já escreva as peças sem inventar?

Esta skill confere. O **[Kit Advogado no Claude](https://go.hotmart.com/Q108766711S)** redige: petição inicial, contestação, revisão de contrato, notificação extrajudicial e explicação para o cliente, todas com as mesmas regras (nada de jurisprudência inventada, campos [PREENCHER] e quadro de conferência no final).

## Aviso

Ferramenta de apoio. A conferência final e a responsabilidade técnica são do advogado. Projeto independente, sem vínculo com a Anthropic.

Licença: MIT
