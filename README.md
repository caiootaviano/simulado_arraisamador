# Simulado Arrais Amador — Prova Teórica

Este projeto nasceu de uma necessidade real: muitos candidatos à habilitação de **Arrais Amador** chegam bem preparados no conteúdo, mas encontram dificuldades na hora da prova por não estarem familiarizados com o formato digital em que ela é aplicada pela Marinha do Brasil.

O objetivo é simples — oferecer um ambiente de treino que replique fielmente a experiência da prova oficial: navegação livre entre questões, temporizador regressivo, gabarito visual e tela de resultado com desempenho por categoria. Assim, no dia da prova, o candidato já conhece o fluxo e pode focar no que importa: o conteúdo.

O projeto é **gratuito, open source e sem cadastro**. Qualquer pessoa pode usar, compartilhar ou contribuir.

---

## Como usar

Acesse pelo navegador — nenhuma instalação necessária.

Para rodar localmente:

```bash
# Python 3
python -m http.server 8080
```

Abra `http://localhost:8080`.

> **Sem servidor?** Abra o `index.html` direto no Firefox. No Chrome, use a flag `--allow-file-access-from-files` ou qualquer servidor local. As questões também estão embutidas no próprio HTML como fallback automático.

---

## Estrutura

```
/
├── index.html       ← aplicação completa (HTML + CSS + JS embutidos)
├── questions.json   ← banco de 80 questões
└── README.md
```

---

## Sobre a prova

| Parâmetro | Valor |
|---|---|
| Questões por simulado | 40 (sorteadas aleatoriamente do banco de 80) |
| Tempo | 1h 47min |
| Aprovação | ≥ 20 acertos (50%) |
| Navegação | Livre entre questões |

**Categorias cobertas:**
- Legislação e Regulamentação (NORMAM-03, habilitações, infrações)
- Navegação e Segurança (RIPEAM, balizamento, luzes, sinais, cartas)
- Meteorologia (Beaufort, frentes, nuvens, barômetro)
- Motores e Mecânica (manutenção, superaquecimento, incêndio, combustível)
- Primeiros Socorros (RCP, afogamento, hipotermia, queimaduras)

---

## Deploy

Hospedagem estática — funciona em GitHub Pages, Netlify ou Vercel sem nenhuma configuração adicional.

```bash
# GitHub Pages
git add . && git commit -m "update" && git push

# Netlify — arraste a pasta em netlify.com/drop

# Vercel
npx vercel
```

---

## Contribuindo

Questões, correções ou sugestões são bem-vindas via Pull Request. O banco de questões fica em `questions.json` — o formato é simples:

```json
{
  "id": 81,
  "categoria": "NAVEGAÇÃO E SEGURANÇA",
  "enunciado": "Texto da questão.",
  "opcoes": ["Alternativa A", "Alternativa B", "Alternativa C", "Alternativa D"],
  "correta": 1
}
```

`"correta"` é o índice 0–3 da opção correta (0 = A, 1 = B, 2 = C, 3 = D).
