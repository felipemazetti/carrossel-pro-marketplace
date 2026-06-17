# 05 — slides.json e entrega no Carousel Studio

A entrega é o editor **Carousel Studio** (`assets/carousel-studio.html`) já populado.
Você monta um `slides.json` e **injeta** no editor (não há motor de build).

## Formato do slides.json
```json
{
  "kit": "editorial",
  "formato": "4:5",
  "paleta": { "bg":"#E9E1D2","fg":"#1B1714","muted":"#6E6357","accent":"#BE4D2E","surface":"#1B1714","cream":"#F7F2E8" },
  "handle": "@usuario",
  "slides": [ ... ]
}
```
- `kit`: editorial | tech | brutalist | serif-classic | clean-sans | warm | playful | corporate
- `formato`: "4:5" (retrato) | "1:1" (quadrado) | "9:16" (stories)

## Tipos de slide
- `capa`: { "tipo":"capa", "kicker":"GUIA", "titulo":"...", "sub":"...", "ghost":"01" }
- `passo`: { "tipo":"passo", "titulo":"...", "corpo":"...", "ghost":"01", "breather": true }
- `insight`: { "tipo":"insight", "texto":"frase forte", "fonte":"atribuição" }
- `lista`: { "tipo":"lista", "titulo":"...", "itens":["a","b","c"] }  (marcador →)
- `stat`: { "tipo":"stat", "numero":"90min", "rotulo":"...", "corpo":"..." }
- `cta`: { "tipo":"cta", "titulo":"...", "acao":"botão", "sub":"..." }

### Tipos elaborados (use pra fugir do "tudo igual")
- `checklist`: lista com ✓ (em vez de seta). Ideal pra "boas práticas", "o que você ganha".
  ```json
  { "tipo":"checklist", "titulo":"Faça assim", "itens":["a","b","c"] }
  ```
- `comparacao`: duas colunas lado a lado — esquerda com ✗ (o errado), direita em acento com ✓ (o certo). Ideal pra "jeito errado / jeito certo", antes/depois, "nós vs eles".
  ```json
  { "tipo":"comparacao", "titulo":"Opcional",
    "esqTitulo":"Sem método", "esqItens":["improviso","retrabalho"],
    "dirTitulo":"Com método", "dirItens":["processo","previsível"] }
  ```
- `citacao`: depoimento/aspas grandes com avatar, nome e cargo. Ideal pra prova social.
  ```json
  { "tipo":"citacao", "texto":"Mudou meu fluxo por completo.",
    "autor":"Ana Souza", "papel":"Head de Growth", "avatar":"(opcional)" }
  ```
- `numeros`: grid de 2–4 mini-stats (número grande + rótulo). Ideal pra resultados/provas.
  ```json
  { "tipo":"numeros", "titulo":"Em 90 dias",
    "itens":[{"numero":"3x","rotulo":"mais rápido"},{"numero":"+40%","rotulo":"de conversão"}] }
  ```

(`ghost` e `breather` são opcionais. `ghost` liga o número gigante de fundo.)

## Destaque de palavra (estilo)
Em qualquer slide, marque palavras pra realçar (`hlT` = texto principal, `hlS` = secundário, índices das palavras) e escolha o ESTILO em `hlStyle`:
- `"cor"` (default): pinta na cor de acento.
- `"marca"`: marca-texto (faixa atrás da palavra).
- `"sub"`: sublinhado de acento.
- `"circ"`: círculo à volta da palavra.
- `"box"`: caixa/contorno.
```json
{ "tipo":"capa", "titulo":"O segredo está no processo",
  "hlT":[3], "hlStyle":"marca" }
```
Use marca-texto/círculo na capa e no CTA pra criar foco — é o que separa um carrossel "caprichado" de um básico. Não realce mais de 1–2 palavras por slide.

## Fundo: cor, gradiente, grão e padrão (por slide)
- `bgColor`: cor sólida do slide.
- `bgGrad`: gradiente — `{ "c1":"#0A0A0A", "c2":"#BE4D2E", "ang":160 }`.
- `grain`: 0–40 — textura/grão sutil sobre o fundo (dá acabamento premium). Ex.: `"grain": 12`.
- `pattern`: `"pontos" | "grade" | "diagonais"`.
Combine gradiente + grão na capa pra um fundo com profundidade em vez de cor chapada.

## Injeção (a entrega)
```python
import json
tpl = open(SKILL_DIR + "/assets/carousel-studio.html", encoding="utf-8").read()
dados = json.dumps(MEU_DICT, ensure_ascii=False)
tpl = tpl.replace('<script id="deck-data" type="application/json"></script>',
                  '<script id="deck-data" type="application/json">' + dados + '</script>')
open(PASTA_SAIDA + "/carrossel-editor.html", "w", encoding="utf-8").write(tpl)
```
Apresente o `carrossel-editor.html`. Tudo (edição, fontes, cores, posicionamento, imagem de fundo, cantos, logo e **Exportar ZIP**) acontece dentro dele. NÃO use `build_carrossel.py` nem `editor_template.html` — foram removidos.

## Tipos de card (estilo notícia/anúncio)
- `tweet`: card de post/rede social.
  ```json
  { "tipo":"tweet", "titulo":"Headline opcional", "sub":"linha opcional",
    "autor":"Claude", "handle":"@claudeai", "verificado":true,
    "texto":"Texto do post. Use **palavra** pra realçar.",
    "img":"(opcional)", "likes":"1,8k", "rts":"205", "replies":"96", "views":"1,7M" }
  ```
- `nota`: card de aviso/nota.
  ```json
  { "tipo":"nota", "titulo":"Headline opcional",
    "icone":"lock|shield|info|alert|star|check|sparkles",
    "cardTitulo":"Título do card", "cardTexto":"Texto do card." }
  ```
