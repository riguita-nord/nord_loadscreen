# 🚀 Loadscreen FiveM – Noctavia RP

Loadscreen moderno, fluido e otimizado para servidores **FiveM**, focado em performance, estética profissional e uma excelente experiência do jogador durante o carregamento.

---

## 📦 Funcionalidades

- 🎬 Fundo com **vídeo** ou **imagem**
- 🎵 Música de carregamento em loop
- 💡 Sistema de **dicas rotativas**
- 📢 Zona de **eventos / anúncios**
- 🔄 Barra de progresso animada
- 🌐 Integração visual com Discord
- 🎨 Interface moderna (blur, animações, neon)
- ⚡ Extremamente leve (HTML / CSS / JS puro)

---

## 📁 Estrutura do Script

loadscreen/
├── fxmanifest.lua
├── index.html
├── style.css
├── script.js
├── assets/
│   ├── img/
│   │   ├── logo.png
│   │   └── background.jpg
│   ├── video/
│   │   └── intro.mp4
│   └── music/
│       └── loading.mp3
└── README.md

---

## ⚙️ Instalação

1. Coloca a pasta **loadscreen** dentro de:
   resources/

2. Abre o ficheiro `server.cfg` e adiciona:
   ensure loadscreen

3. Reinicia o servidor ou executa:
   refresh
   ensure loadscreen

---

## 🎥 Configuração do Fundo

### Vídeo (Recomendado)
Coloca o vídeo em:
assets/video/intro.mp4

### Imagem (Alternativa)
Edita o ficheiro `style.css` para usar uma imagem de fundo.

---

## 🎵 Música

Coloca a música em:
assets/music/loading.mp3

---

## 💡 Sistema de Dicas

Edita o ficheiro `script.js` e altera o array de dicas conforme o teu servidor.

---

## 📢 Eventos / Anúncios

Podes adicionar eventos rotativos diretamente no `script.js`.

---

## 🎨 Personalização

- Cores → style.css
- Textos → index.html / script.js
- Logo → assets/img/logo.png
- Vídeo → assets/video/
- Música → assets/music/

---

## ⚠️ Recomendações

- Vídeos até 20MB
- Música em mp3
- Evitar scripts externos pesados
- Manter o loadscreen leve para carregamento rápido

---

## 🛠️ Requisitos

- FiveM atualizado
- Chromium (default FiveM)
- Não requer ESX ou QBCore

---

## 📜 Licença

Uso livre para servidores RP.
Proibida a revenda ou redistribuição sem autorização.

---

## 👑 Créditos

Desenvolvido para **Noctavia RP**
Nord / Noctavia Dev Team

Bom roleplay!
