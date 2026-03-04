# 🐒 Aleuci Vem Aí!

> Contagem regressiva em tempo real para a chegada do **Aleuci** ao Brasil em setembro de 2026.

![Preview](https://img.shields.io/badge/status-ao%20vivo-brightgreen?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 🍌 Sobre o projeto

Site de contagem regressiva temático (memes de macaco 🐒) construído com **HTML, CSS e JavaScript puros**, sem dependências externas. Funciona 100% offline diretamente no navegador.

---

## ✨ Funcionalidades

- ⏱ **Contagem regressiva em tempo real** — dias, horas, minutos e segundos atualizados a cada segundo
- 📊 **Barra de progresso** — exibe a porcentagem da espera já transcorrida (desde 4 mar 2026)
- 🎉 **Tela de celebração** — ao zerar, exibe a mensagem _"Aleuci chegou ao Brasil!"_ com confetes animados
- 🐒 **Meme quotes** — 10 frases rotativas que trocam a cada 4 s (ou ao clicar nos emojis)
- 🍌 **Fundo animado** — emojis flutuantes em loop contínuo
- 📱 **Totalmente responsivo** — layout adaptativo para mobile e desktop
- 🔍 **SEO completo** — Open Graph, Twitter Card, JSON-LD e favicon SVG embutido

---

## 🚀 Como rodar

Não requer instalação nem servidor. Basta abrir o arquivo:

```bash
# Clone o repositório
git clone https://github.com/lukarmar/aleuci-vem-ai.git
cd aleuci-vem-ai

# Abra no navegador
open index.html          # macOS
xdg-open index.html      # Linux
start index.html         # Windows
```

Ou acesse diretamente pelo GitHub Pages / Vercel (se configurado).

---

## 🗂 Estrutura

```
aleuci-vem-ai/
└── index.html   # Tudo em um único arquivo (HTML + CSS + JS)
```

---

## 🎨 Tecnologias & técnicas

| Recurso            | Detalhe                                                           |
| ------------------ | ----------------------------------------------------------------- |
| Gradientes CSS     | Fundo, cards e texto com `linear-gradient` e `radial-gradient`    |
| Animações CSS      | `@keyframes`: fadeIn, bounce, shimmer, wobble, spin, confettiFall |
| `clamp()`          | Tipografia e espaçamentos fluidos sem media queries excessivas    |
| Grid CSS           | Layout da contagem responsivo com `grid-template-columns`         |
| `backdrop-filter`  | Efeito glassmorphism nos cards                                    |
| JSON-LD            | Schema `Event` para rich results no Google                        |
| Open Graph         | Preview rico em WhatsApp, Telegram, Facebook e LinkedIn           |
| SVG favicon inline | Sem necessidade de arquivo externo                                |
| `100dvh`           | Suporte correto à barra do navegador em dispositivos móveis       |

---

## 📸 Preview

```
🐒🙈🙉🙊🐒
  ALEUCI VEM AÍ!
  Contagem regressiva para o maior retorno do Brasil 🍌

  ┌────────┬────────┬────────┬────────┐
  │  🍌    │  🕐    │  ⏱️    │  🔥    │
  │  181   │  14   │  32   │  07   │
  │  DIAS  │ HORAS │  MIN  │  SEG  │
  └────────┴────────┴────────┴────────┘
```

---

## 📄 Licença

MIT © [lukarmar](https://github.com/lukarmar)
