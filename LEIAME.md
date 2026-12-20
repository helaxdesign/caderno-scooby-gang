# Caderno dos Scooby Gang

Um caderno-scrapbook que vira página como um livro de verdade. As contas e os relatórios ficam guardados no **Firebase**. O site em si fica no **GitHub Pages**.

## 1. Firebase (contas e relatórios)

1. Entre em <https://console.firebase.google.com> e clique em **Criar projeto**. Pode chamar de `caderno-scooby-gang`. O Google Analytics não é necessário.
2. No menu da esquerda, abra **Criação → Authentication → Vamos começar**. Na aba **Método de login**, ative **E-mail/senha**.
3. Abra **Criação → Firestore Database → Criar banco de dados**:
   - escolha o local `southamerica-east1 (São Paulo)`;
   - escolha **modo de produção**.
4. Ainda no Firestore, abra a aba **Regras**. Apague o que estiver lá, cole todo o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
5. Clique na engrenagem **⚙ → Configurações do projeto**. Em **Seus apps**, clique no ícone **`</>`** (Web), dê um nome qualquer e **não** marque Hosting.
6. Vai aparecer um bloco `const firebaseConfig = { ... }`. Copie os valores para o arquivo `firebase-config.js`.
   - Esses valores **não são segredo**: quem protege os dados são as regras do passo 4.

## 2. GitHub Pages (o site)

1. Crie uma conta em <https://github.com>, se ainda não tiver.
2. Crie um repositório novo (**New repository**) chamado `caderno-scooby-gang`, marcado como **Public**.
3. Na página do repositório, clique em **uploading an existing file** e arraste **todos** os arquivos desta pasta:
   - `index.html`
   - `firebase-config.js`
   - `firestore.rules`
   - `.nojekyll`
   - `LEIAME.md`
   - a pasta `img`

   Depois clique em **Commit changes**.
4. Vá em **Settings → Pages**. Em *Branch*, escolha `main` e `/ (root)` e clique em **Save**.
5. Em 1 ou 2 minutos o site aparece em `https://SEU-USUARIO.github.io/caderno-scooby-gang/`.

## 3. Liberar o endereço no Firebase

No Firebase, abra **Authentication → Configurações → Domínios autorizados → Adicionar domínio** e adicione `SEU-USUARIO.github.io`.

## 4. Primeiro acesso (faça isso antes de mandar o link pros amigos!)

1. Abra o site, clique em **entrar** e depois em **criar conta**, com seu e-mail e uma senha.
2. Monte seu perfil: nome, codinome, cor e letra.
3. Clique em **sou a dona**.
   - Só a **primeira** pessoa que clicar vira a dona, e isso não muda mais pelo site.
4. Pronto. Agora é só mandar o link. Quando alguém criar perfil, aparece um número no botão rosa **aprovar**.

## Bom saber

- No GitHub Pages gratuito, o repositório e o site são **públicos**: qualquer pessoa com o link vê as páginas, as fotos e os relatórios. Só quem tem perfil aprovado consegue escrever.
- Para trocar uma foto, substitua o arquivo na pasta `img` com o **mesmo nome**.
- Se você perder o acesso de dona, dá pra corrigir pelo console do Firebase: em **Firestore → config → admin**, troque o `uid` pelo seu. O seu `uid` aparece em **Authentication → Usuários**.
