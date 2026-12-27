# Patajunta

Site da Patajunta, uma central de compras operada por agentes de IA para pet shops independentes. Piloto em preparação em Curitiba.

É uma página estática em HTML e CSS, sem dependências, sem JavaScript, sem coleta de dados e sem pedidos a terceiros.

## Arquivos

- `index.html`: a página
- `assets/estilo.css`: o visual
- `assets/gabarito.woff2`: fonte Gabarito, licença SIL OFL 1.1 em `assets/gabarito-LICENSE.txt`
- `assets/favicon.svg`: ícone da aba

Para ver localmente, abra `index.html` no navegador. O GitHub Pages publica a raiz do branch `main` a cada envio.

## Como ligar o formulário de cadastro

O GitHub Pages só serve arquivos. O formulário precisa de um serviço que receba os dados por HTTPS, ainda não escolhido.

1. Defina quais dados serão pedidos, para quê, por quanto tempo ficam guardados e quem responde por eles. Publique esse aviso de privacidade antes de coletar qualquer dado.
2. Em `index.html`, edite só a seção `id="cadastro"`, entre os comentários `CADASTRO: início` e `CADASTRO: fim`. Mantenha o `id`.
3. Troque o título e coloque o formulário depois dele, com um `<label>` por campo e o endereço do serviço em `action`:

   ```html
   <form class="cadastro-form" action="https://ENDERECO-DO-SERVICO" method="post">
     <!-- campos e botão de envio -->
   </form>
   ```

4. Em `assets/estilo.css`, ponha os estilos no bloco "Cadastro", com nomes que começam com `.cadastro`.
5. Na abertura da página, troque o texto "Cadastro das lojas em breve" por um link para `#cadastro`.
6. Teste envio, erro e uso por teclado antes de divulgar.

## Buscadores

A página usa `noindex, nofollow` enquanto o piloto está em preparação. Para aparecer nas buscas, remova a tag `robots` de `index.html`. Não use `robots.txt` para bloquear: ele impediria o buscador de ler o `noindex`.

## Domínio próprio

Todos os caminhos são relativos, então a página funciona em `/patajunta/` e na raiz de um domínio, sem mudança no código.
