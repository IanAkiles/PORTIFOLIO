# Portfólio de Ian Akiles

[Ver o portfólio publicado](https://ianakiles.com.br/)

Site estático com projetos, contato e experiências interativas. A página usa módulos JavaScript, então rode a prévia por HTTP.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Execute o comando na raiz da cópia local e abra `http://127.0.0.1:8000/`.

- [`index.html`](index.html) é a página principal.
- [`js/data.js`](js/data.js) reúne o conteúdo dos projetos.
- [`media/SOURCES.md`](media/SOURCES.md) registra a origem das mídias.

## Conferir uma alteração no catálogo

Edite a entrada em `js/data.js`, abra a prévia local por HTTP e confira se o card aparece na categoria esperada. Abra o destino em uma nova guia para verificar se ele corresponde à descrição. Se alterar a capa, confirme que o caminho relativo resolve também na versão de tela estreita.
