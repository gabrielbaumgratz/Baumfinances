# Baumfinances

Aplicativo de controle financeiro pessoal, instalável no iPhone e no desktop (PWA). Feito em React 18, sem bibliotecas de UI nem de gráficos, e com os dados salvos no próprio aparelho.

## Funcionalidades

- Painel geral com o resumo do mês e gráfico em arco desenhado em SVG
- Cadastro de gastos fixos, gastos variáveis, faturas de cartão e rendas
- Meta de economia mensal
- Gesto de deslizar para editar ou excluir um lançamento
- Modal no estilo iOS e animação de abertura
- Dados salvos no próprio aparelho, em `localStorage`

## Tecnologias

- React 18 e JSX
- Estilos inline (CSS-in-JS), sem dependências de UI
- SVG para o gráfico
- `localStorage` para persistência
- PWA (manifest e meta tags da Apple)

## Estrutura

```
src/
├── App.jsx              # componente principal
├── index.js             # ponto de entrada
├── data/seed.js         # dados iniciais e formatadores
├── hooks/useStore.js    # estado com persistência em localStorage
└── components/
    ├── SwipeRow.jsx     # deslizar para editar ou excluir
    ├── RainbowChart.jsx # gráfico em arco
    ├── Modal.jsx        # modal estilo iOS
    └── Splash.jsx       # animação de abertura
public/
├── index.html           # meta tags de PWA e iOS
└── manifest.json
```

## Como rodar

```bash
npm install
npm start          # desenvolvimento
npm run build      # build de produção
```

## Instalar no iPhone

1. Abra o link no Safari
2. Toque em compartilhar e em "Adicionar à Tela de Início"
3. O app abre em tela cheia, sem a barra do navegador

## Deploy no GitHub Pages

```bash
npm install --save-dev gh-pages
```

No `package.json`, adicione `"homepage": "https://SEU_USUARIO.github.io/Baumfinances"` e os scripts `"predeploy": "npm run build"` e `"deploy": "gh-pages -d build"`. Depois rode `npm run deploy` e, no GitHub, escolha a branch `gh-pages` em Settings → Pages.

## Ícones

Coloque `icon-192.png` (192x192) e `icon-512.png` (512x512) em `public/`.
