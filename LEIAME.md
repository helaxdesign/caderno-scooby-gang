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

## 4. Primeiro acesso (antes de mandar o link pros amigos!)

O login é feito com **codinome + senha**.

1. A Stassie abre o site, clica em **entrar**, digita o codinome **`Mistica`** e a senha que ela escolher, e clica em **criar conta**.
2. A conta "Mistica" vira **adm** automaticamente e já ganha o perfil pronto: Mística, letra roxa elegante (Pinyon Script, que é reservada pra ela).
3. Depois disso, os outros criam conta do mesmo jeito, com o próprio codinome e senha. Quando alguém faz isso, aparece um número no botão rosa **aprovar**.

## Tramas e adesivos

- **Tramas:** só a Mística vê o botão **nova trama**. Cada trama vira uma página de título grandona (sempre do lado direito do livro). Os relatórios enviados para ela aparecem logo depois, em ordem. Quem tem perfil aprovado também pode postar no **Geral**, fora das tramas. Dá pra editar a trama pelo "editar" no canto da página dela, e excluir só enquanto ela não tem relatórios.
- **Adesivos:** quem tem perfil aprovado vê o botão **adesivos**. Mande uma foto que a máquina recorta o fundo e coloca a borda branca. O adesivo fica disponível pra todo mundo usar nos relatórios.
- Sempre que o arquivo `firestore.rules` mudar, ele precisa ser colado de novo em **Firestore Database → Rules → Publish**.

## Bom saber

- No GitHub Pages gratuito, o repositório e o site são **públicos**: qualquer pessoa com o link vê as páginas, as fotos e os relatórios. Só quem tem perfil aprovado consegue escrever.
- **Esqueceu a senha?** O site não manda e-mail. Quem tem acesso ao Firebase faz assim: abre **Authentication → Users**, apaga a conta da pessoa e ela cria de novo com o mesmo codinome. Os relatórios antigos dela não voltam sozinhos.
- Para trocar uma foto, substitua o arquivo na pasta `img` mantendo o **mesmo nome**.
