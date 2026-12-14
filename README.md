# litioenergia.com.br

Site estático, arquivo único (`index.html`), sem build.

## Publicar no GitHub Pages

Envie `index.html`, `CNAME` e `.nojekyll`.  
Em **Settings → Pages**, escolha a branch `main` e a pasta `/`.

### DNS no Registro.br
Quatro registros **A** no `@`:
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

E um **CNAME** em `www` apontando para o domínio do GitHub Pages (ou para o próprio domínio).

## Comentários públicos (Cusdis)

O site usa **Cusdis** para comentários públicos sem login.

1. Crie uma conta gratuita em https://cusdis.com
2. Crie um novo projeto / website
3. Copie o **App ID**
4. Abra o `index.html` e substitua `COLOQUE_SEU_APP_ID_AQUI` pelo seu App ID real
5. Salve e publique novamente

Os comentários ficam em moderação até você aprovar no painel do Cusdis.

## Outras observações

- Antes de publicar: confirme os dados de produção e investimento nas fontes.
- O formulário de contato abre o e-mail do visitante (sem servidor).
- Site criado por Guilherme Morais Nascimento (guilhermenascimento867@gmail.com).
