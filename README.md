# MK PRO TÉCNICO

App de gestão técnica. Versão atual: veja `MK_APP_VERSION` dentro do `index.html`.

## Como publicar no GitHub Pages
1. Crie um repositório (ex.: `mk-pro-tecnico`).
2. Envie os arquivos `index.html`, `.nojekyll` e `README.md` para a raiz (branch `main`).
3. Em **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`, pasta `/ (root)`.
4. O link será: `https://SEUUSUARIO.github.io/mk-pro-tecnico/`

## Como lançar uma atualização
1. Abra o `index.html` e mude `const MK_APP_VERSION = "1.0.1";` para a nova versão (ex.: `"1.0.2"`).
2. Envie o arquivo para o GitHub (substitui o antigo).
3. Os celulares detectam a nova versão e atualizam sozinhos.
