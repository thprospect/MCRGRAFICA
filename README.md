# Gráfica MCR - Site para GitHub e Vercel

Projeto estático pronto para subir no GitHub e publicar na Vercel.

## Estrutura

```txt
.
├── index.html
├── package.json
├── vercel.json
├── .gitignore
└── assets/
    ├── css/
    ├── js/
    └── img/
```

## Como subir no GitHub

1. Crie um repositório novo no GitHub.
2. Extraia este ZIP no seu computador.
3. Abra a pasta no terminal e rode:

```bash
git init
git add .
git commit -m "site inicial grafica mcr"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
git push -u origin main
```

## Como publicar na Vercel

### Opção 1: Pela interface da Vercel

1. Entre em https://vercel.com
2. Clique em **Add New > Project**.
3. Importe o repositório do GitHub.
4. Em Framework Preset, selecione **Other**.
5. Build Command pode ficar vazio ou usar `npm run build`.
6. Output Directory deixe vazio.
7. Clique em **Deploy**.

### Opção 2: Pelo terminal

```bash
npm install
npx vercel
npx vercel --prod
```

## Domínio personalizado

Na Vercel, abra o projeto, vá em **Settings > Domains** e adicione o domínio desejado.
Depois configure os DNS conforme a Vercel informar.
