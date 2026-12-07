# APIs de IA «sem chave» — o que foi medido

Relatório gerado por `node tools/keyless-scan.mjs` em **2026-12-07** (2026-12-07T15:45:12.648Z). Dados completos: [`docs/APIS-sem-chave.json`](APIS-sem-chave.json).

Este ficheiro é **gerado automaticamente** pelo workflow `.github/workflows/keyless-scan.yml`.
Não editar à mão: a próxima execução substitui-o.

## Método

| etapa | pedido | o que prova |
|---|---|---|
| 1 | `GET <base>/models`, sem `Authorization`, sem cookies, 8 s de limite | que a **lista de modelos** é pública |
| 2 (confirmar) | `POST <base>/chat/completions`, `max_tokens: 1`, sem `Authorization` | que a **geração** é aberta — só esta etapa conclui «gera sem chave» |

Fonte dos candidatos: `https://models.dev/api.json`. Nada de CAPTCHA, paywall ou *user-agent* falsificado.

## Resultado

| etapa 1 — catálogo público | nº |
|---|---|
| candidatos sondados | 46 |
| `200` na lista de modelos («sem-chave») | 19 |
| `401`/`403` («exige-chave») | 22 |
| indeterminado | 5 |

| etapa 2 — geração sem chave | nº |
|---|---|
| endpoints confirmados na etapa 2 | 19 |
| **geram sem chave** | **1** |
| recusaram | 18 |

### Geram sem chave (confirmado por geração real)

| fornecedor | endpoint | modelo |
|---|---|---|
| pollinations-control | `https://text.pollinations.ai/openai` | `openai-fast` |

### Catálogo público mas geração fechada

| fornecedor | HTTP |
|---|---|
| subq | 401 |
| sambanova | 401 |
| aigrow | 401 |
| zerogpu | 401 |
| bumo | 401 |
| nokeep | 401 |
| isoquant | 401 |
| above | 401 |
| unrestricted | 401 |
| cheapllm | 401 |
| umans-ai-coding-plan | 401 |
| opencode-go | 400 |
| inferall | 401 |
| sarvam | 403 |
| logits | 401 |
| sparrowcodes | 401 |
| inferenceapis | 401 |
| powerspring | 401 |

## Conclusão

**Uma lista de modelos pública não é uma API de geração aberta.** 19 endpoints responderam `200` na lista de modelos e apenas 1 aceitaram gerar sem credencial. A conclusão «gera sem chave» só é tirada quando há uma resposta gerada.

O único endpoint usado pela aplicação para analisar documentos é o declarado em
`server/providers.mjs` (`pollinations`), com o prompt publicado em `docs/PRIVACIDADE.md`.
Este relatório **não** acrescenta fornecedores automaticamente: um endpoint novo exige
revisão humana e declaração de privacidade antes de receber qualquer conteúdo.
