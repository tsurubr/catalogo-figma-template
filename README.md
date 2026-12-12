# Template: Publicando seu Catálogo do Figma no GitHub Pages

Siga os passos abaixo para colocar o seu projeto do Figma no ar gratuitamente.

## 1. Copie este template para a sua conta
1. No topo desta página, clique no botão verde **Use this template** > **Create a new repository**.
2. Em **Repository name**, escolha um nome curto, sem espaços e sem acentos (ex: `meu-catalogo`).
3. Deixe marcado como **Public** e clique em **Create repository**.

## 2. Pegue o código no Figma
1. Abra o seu projeto no Figma e clique no botão de **Play (Present)** no canto superior direito.
2. Em **Options** (topo direito), marque **Fit width**.
3. Clique em **Share** e mude a permissão para **"Anyone with the link" → "can view"**.
4. Clique em **Get embed code** (`</>`) e depois em **Copy code**.

## 3. Cole o código no seu repositório
1. No seu novo repositório no GitHub, clique no arquivo **`index.html`**.
2. Clique no ícone de lápis (**Edit this file**) no canto superior direito.
3. Troque o texto dentro de `<title>Meu Catálogo</title>` pelo nome do seu projeto.
4. Apague o parágrafo `<p>...</p>` indicado nos comentários e cole (`Ctrl + V`) o código `<iframe>...</iframe>` copiado do Figma.
5. *(Opcional)* Para esconder a barra do Figma, adicione `&hide-ui=1` logo antes da aspa final do link `src="..."`.
6. Clique no botão verde **Commit changes...** e confirme.

## 4. Ative o site (GitHub Pages)
1. Clique na aba **Settings** (menu superior).
2. No menu lateral esquerdo, clique em **Pages**.
3. Em **Branch**, mude de `None` para **`main`** e clique em **Save**.
4. Aguarde de 1 a 2 minutos e atualize a página (`F5`). O link do seu site aparecerá no topo!
