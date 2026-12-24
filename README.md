# Minecraft Book Studio

Editor que divide textos longos em páginas de livro do Minecraft (Java Edition 1.21.4). Você escreve no navegador e cola no jogo, página por página.

**[Abrir o site](https://pauloandss.github.io/minecraft-bookstudio/)**

![Biblioteca com livros de exemplo](docs/tela.png)

## Funcionalidades

- **Paginação automática:** 19 caracteres por linha, 14 linhas por página e até 100 páginas
- **Códigos de cor:** `&c`, `§l` e outros não contam no limite da linha
- **Quebra manual:** digite `//` para começar uma nova página
- **Rascunhos e livros:** ficam salvos no navegador, com `localStorage`
- **Busca:** por título e por categoria
- **Leitor:** um botão para copiar cada página

## Tecnologias

HTML, CSS e JavaScript puro, com módulos ES e separação entre modelos, telas e controladores.

## Como rodar

Os módulos precisam de um servidor local:

```bash
python3 -m http.server 8000
```

Depois abra `http://localhost:8000`.

O algoritmo de paginação está em [`js/controller/formatter.js`](js/controller/formatter.js).
