# Entre Três Mundos — RPG de Fases

## Estrutura do projeto

- `index.html`: página principal do jogo.
- `css/style.css`: aparência e layout.
- `js/game.js`: lógica do jogo.
- `assets/`: imagens e sprites utilizados pelo jogo.
- `.nojekyll`: evita processamento desnecessário pelo GitHub Pages.

## Executar localmente

Mantenha a estrutura das pastas e abra `index.html` em um navegador moderno. Para testar via servidor local, execute na pasta do projeto:

```bash
python -m http.server 8000
```

Depois abra `http://localhost:8000`.

## Publicar no GitHub Pages

1. Envie o conteúdo desta pasta para a raiz de um repositório GitHub.
2. Abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione a branch `main` e a pasta `/ (root)`.
5. Salve e aguarde a publicação.

Não envie apenas `game.js`: o jogo precisa de `index.html`, `css/style.css` e de todos os arquivos de `assets/`.
