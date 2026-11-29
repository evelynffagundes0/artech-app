# App Artech — versão independente do Claude

Esta pasta é o app completo da Artech para rodar fora do Claude, sem mensalidade:

- **Dados:** Firebase (Google), plano gratuito, sem cartão.
- **Site do app:** GitHub Pages, também grátis.
- **Login:** conta Google. Só os e-mails que você autorizar conseguem entrar.

Faça os passos abaixo no computador, com calma. Vai levar uns 30 minutos.

> **Importante:** o arquivo `backup-artech-2026-11-29.json` tem os dados dos seus clientes. **Não envie esse arquivo para o GitHub.** Ele serve só para importar os dados no passo 5.

---

## Passo 1 — Criar o projeto no Firebase

1. Acesse **console.firebase.google.com** e entre com a sua conta Google.
2. Clique em **Criar um projeto** e dê o nome **Artech**. Pode desativar o Google Analytics.
3. No menu da esquerda, vá em **Criação → Firestore Database → Criar banco de dados**.
   - Local: **southamerica-east1 (São Paulo)**.
   - Escolha **modo de produção**.
4. Ainda no Firestore, abra a aba **Regras**:
   - apague tudo o que estiver lá;
   - cole o conteúdo do arquivo `firestore.rules`;
   - troque os dois e-mails pelos e-mails Google seus e do Josoel, em letras minúsculas;
   - clique em **Publicar**.
5. No menu, vá em **Criação → Authentication → Vamos começar**.
   - Em **Método de login**, ative o **Google**.
   - Escolha o seu e-mail de suporte e salve.
6. Clique na engrenagem → **Configurações do projeto** → em **Seus apps**, clique no ícone **</>** (Web).
   - Dê o nome **Artech** e registre.
   - Vai aparecer um bloco `firebaseConfig` com `apiKey`, `authDomain` e outros dados.

## Passo 2 — Preencher o arquivo de configuração

Abra o arquivo `firebase-config.js` no Bloco de Notas e faça duas coisas:

- troque cada `COLE_AQUI` pelos valores do bloco `firebaseConfig`;
- troque os dois e-mails da lista `ARTECH_USUARIOS`. Use os mesmos e-mails das regras.

Salve o arquivo.

## Passo 3 — Publicar o app (GitHub Pages)

1. Crie uma conta grátis em **github.com**.
2. Clique em **New repository**.
   - Nome: **artech-app**.
   - Marque **Public**. O plano grátis exige isso para o Pages funcionar. Os dados continuam protegidos pelo login e pelas regras do Firebase.
   - Clique em **Create repository**.
3. Clique em **uploading an existing file**.
4. Arraste **todos os arquivos desta pasta, menos o backup .json**, e clique em **Commit changes**.
5. Vá em **Settings → Pages**.
   - Em **Branch**, escolha **main** e a pasta **/ (root)**.
   - Clique em **Save**.
6. Em 1 a 2 minutos o app fica no ar em: `https://SEU-USUARIO.github.io/artech-app/`

## Passo 4 — Liberar o endereço no login do Google

No Firebase, vá em **Authentication → Configurações → Domínios autorizados → Adicionar domínio** e coloque:

```
SEU-USUARIO.github.io
```

## Passo 5 — Entrar e trazer os dados

1. No celular, abra o endereço do app no **Chrome** e toque em **Entrar com Google**.
2. Mande o arquivo `backup-artech-2026-11-29.json` para o celular, pelo WhatsApp ou pelo Google Drive.
3. No app, toque na **engrenagem** → **Importar backup** e escolha o arquivo.
4. Confirme. Clientes, fazendas, serviços e financeiro aparecem na hora.

## Passo 6 — Instalar no celular

Há duas formas:

- **Mais simples:** no Chrome, toque nos **⋮ → Instalar app** (ou "Adicionar à tela inicial"). Fica com ícone próprio, igual a um aplicativo.
- **Arquivo APK, para mandar pelo WhatsApp:**
  1. Acesse **pwabuilder.com** e cole o endereço do app.
  2. Clique em **Package for stores → Android → Download**.
  3. Dentro do arquivo baixado está o **APK**. Na hora de instalar, o celular vai pedir para permitir "instalar apps desconhecidos". É normal.

---

## Como ficam as atualizações

- **Pelo Claude, automático:** conecte o GitHub em **Claude → Configurações → Conectores**. A partir daí eu mesma envio as alterações para o repositório, e elas chegam no app de vocês sozinhas.
- **Sem conectar o GitHub:** quando eu te mandar um `index.html` novo, entre no repositório no GitHub e envie o arquivo por cima do antigo.

## Limites do plano gratuito

- O Firebase grátis permite 50 mil leituras e 20 mil gravações por dia, e 1 GB de dados. Para a Artech isso sobra.
- Imagens de mapas são compactadas e guardadas no próprio banco.
- PDFs e imagens muito grandes, acima de cerca de 700 KB, não entram. Use um print da tela ou o arquivo KML.
- A previsão do tempo e o comando por voz não fazem parte desta versão.
