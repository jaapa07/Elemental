# Elemental Echo

Jogo de aventura offline em português (Canvas 2D, câmera 2.5D) com o trio elemental Aqua, Faísca e Vento.

**Jogar online:** https://jaapa07.github.io/Elemental/ (depois de ativar o GitHub Pages, veja abaixo)

## Como jogar

- **No navegador, sem instalar:** abra o link acima ou o arquivo `Elemental-Echo.html`.
- **Instalar no celular:** abra o link no Chrome (Android) ou no Safari (iPhone) e escolha "Adicionar à tela inicial". Depois do primeiro acesso, o jogo funciona sem internet.
- **Instalar no PC:** abra o link no Chrome ou no Edge e clique no ícone de instalar na barra de endereço.

## Ativar o GitHub Pages (uma vez)

1. No repositório, abra **Settings › Pages**.
2. Em **Build and deployment › Source**, escolha **GitHub Actions**.
3. Abra a aba **Actions**, escolha **Publicar jogo no GitHub Pages** e clique em **Run workflow**. Também dá para fazer qualquer push no `main`.
4. Em 1 ou 2 minutos, o jogo fica disponível em https://jaapa07.github.io/Elemental/

A cada push no `main`, o site é atualizado sozinho com o conteúdo da pasta `web/`.

## Desenvolvimento

O código fica em `echo/`. Depois de mudar o código, rode `node tests/check.cjs` e `python3 build_echo.py`. O build atualiza `Elemental-Echo.html` e a pasta `web/`; faça commit dos dois. Veja `LEIA-ME.md` (como jogar) e `CLAUDE.md` (continuidade do desenvolvimento).
