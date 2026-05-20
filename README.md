# Simulado Arrais Amador — Prova Teórica

Simulado interativo da prova teórica de **Arrais Amador** (Marinha do Brasil), com visual retro de aplicação desktop Windows XP. Hospedagem 100% estática — zero dependências, zero build step.

---

## Estrutura

```
/
├── index.html       ← aplicação completa (HTML + CSS + JS embutidos)
├── questions.json   ← banco de 80 questões
└── README.md
```

---

## Como executar

### Opção 1 — Servidor local (recomendado para desenvolvimento)

```bash
# Python 3
python -m http.server 8080

# Node.js (sem instalar nada)
npx serve .

# PHP
php -S localhost:8080
```

Abra `http://localhost:8080` no navegador.

### Opção 2 — Abrir como arquivo local (`file://`)

Chrome e Edge bloqueiam `fetch()` em `file://`. Use uma das soluções:

- Abra no **Firefox** (permite fetch local por padrão)
- Use o Chrome com a flag: `chrome --allow-file-access-from-files`
- Ou use qualquer servidor local da Opção 1

> **Fallback automático:** se `questions.json` não puder ser carregado, o simulado usa automaticamente as 80 questões embutidas no próprio `index.html`. A prova funciona em qualquer cenário.

---

## Deploy em hospedagem estática

### GitHub Pages

```bash
git init
git add .
git commit -m "Simulado Arrais Amador"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/SEU_REPO.git
git push -u origin main
```

Ative em: **Settings → Pages → Branch: main / root**. Pronto.

### Netlify

Arraste a pasta do projeto para [netlify.com/drop](https://netlify.com/drop). Deploy imediato.

### Vercel

```bash
npx vercel
```

---

## Banco de questões

O arquivo `questions.json` contém **80 questões** distribuídas em 5 categorias:

| Categoria | Questões |
|-----------|----------|
| Legislação e Regulamentação | 16 |
| Navegação e Segurança | 20 |
| Meteorologia | 16 |
| Motores e Mecânica | 14 |
| Primeiros Socorros | 14 |

### Adicionar ou editar questões

Cada questão segue o formato:

```json
{
  "id": 81,
  "categoria": "NAVEGAÇÃO E SEGURANÇA",
  "enunciado": "Texto da questão aqui.",
  "opcoes": [
    "Alternativa A",
    "Alternativa B",
    "Alternativa C",
    "Alternativa D"
  ],
  "correta": 1
}
```

O campo `"correta"` é o **índice 0–3** da opção correta (0 = A, 1 = B, 2 = C, 3 = D).

---

## Funcionamento da prova

| Parâmetro | Valor |
|-----------|-------|
| Questões por prova | 40 (sorteadas aleatoriamente) |
| Tempo total | 1h 47min (6420 segundos) |
| Critério de aprovação | ≥ 20 acertos (50%) |
| Navegação | Livre — você pode voltar e avançar à vontade |

- Timer fica **amarelo** abaixo de 15 min e **vermelho** abaixo de 5 min  
- Ao zerar o tempo a prova é encerrada automaticamente  
- O botão "Encerrar Prova" exibe um modal com o número de questões em aberto  
- A tela de resultado mostra pontuação, status (APROVADO / REPROVADO), breakdown por categoria e gabarito detalhado das 40 questões

---

## Compatibilidade

- Chrome, Firefox, Edge, Safari (versões modernas)
- Desktop first; adaptado para tablet (≤ 800 px) e mobile (≤ 600 px)
- Sem dependências externas — funciona offline após o primeiro carregamento
