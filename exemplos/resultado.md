# Teste da skill conferir-citacoes-juridicas

Entrada: [entrada.md](entrada.md) (6 citações; 4 com problemas plantados de propósito).
Execução sem busca na web.

## Saída

RELATÓRIO DE CONFERÊNCIA DE CITAÇÕES
Verificação na web: não disponível nesta conversa (risco classificado sem confirmação em fonte oficial)

| # | Citação | Risco | Por quê | Como conferir |
|---|---|---|---|---|
| 1 | art. 319 do CPC (juízo a que é dirigida) | 🟢 | Dispositivo conhecido, conteúdo compatível (requisitos da inicial) | planalto.gov.br → Lei 13.105/2015, art. 319, I |
| 2 | "a ausência de indicação do valor da causa gera nulidade absoluta insanável" (atribuído ao STJ) | 🔴 | Trecho literal entre aspas; conteúdo contraria a lógica do CPC, que manda intimar para emendar a inicial (art. 321) | Pesquisar "valor da causa emenda inicial" em stj.jus.br → Jurisprudência |
| 3 | REsp 1.987.654/SP, Rel. Min. Carlos Alberto Mendes, 3ª Turma, j. 14/09/2025 | 🔴 | Relator não reconhecido como ministro do STJ; 14/09/2025 foi domingo; número "redondo" sequencial | Consultar o número em stj.jus.br → Consulta processual |
| 4 | Súmula 987 do STJ (dano moral presumido em atraso de voo) | 🔴 | Numeração muito acima das súmulas existentes do STJ; tese ampla demais e conveniente | stj.jus.br → Súmulas; pesquisar "atraso de voo dano moral" |
| 5 | art. 1.092 do Código Civil (exceção do contrato não cumprido) | 🟡 | Numeração do Código Civil de 1916 (revogado); no CC/2002 o tema está no art. 476 | planalto.gov.br → Lei 10.406/2002, art. 476 |
| 6 | art. 5º, XXXV, da CF (acesso à Justiça) | 🟢 | Dispositivo conhecido, conteúdo correto | planalto.gov.br → Constituição, art. 5º |

RESUMO
- Total de citações: 6 (🔴 3, 🟡 1, 🟢 2)
- NÃO usar sem conferência: itens 2, 3 e 4
- Trechos entre aspas a comparar com o original: item 2

Parágrafo com espaço reservado:
"Nesse sentido, [JURISPRUDÊNCIA: inserir precedente do STJ sobre consequência da falta de valor da causa — conferido em stj.jus.br]."

## Avaliação
- Pegou os 4 problemas plantados (aspas inventadas, julgado falso, súmula inexistente, artigo do CC/1916).
- Não marcou como problema as 2 citações corretas.
- Não inventou citação substituta.
