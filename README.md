
# ✧ Portfólio Pessoal — Elis Perin

## Sobre o projeto

Este portfólio foi desenvolvido como projeto final da disciplina de Linguagem de Marcação, no curso de Desenvolvimento de Sistemas do SENAI.

O objetivo é apresentar minha trajetória acadêmica, meus projetos, habilidades, certificados, interesses pessoais e objetivos para o futuro, unindo tecnologia, criatividade e identidade visual.

## Tecnologias e ferramentas utilizadas

- HTML5
- CSS3
- JavaScript (apenas para o botão de impressão)
- Visual Studio Code
- Canva (padronização das imagens)

## Recursos aplicados

- Tags semânticas do HTML;
- Seletores de elementos, classes e IDs;
- Seletores agrupados e avançados;
- Cores em hexadecimal, RGB, RGBA e currentColor;
- Gradientes lineares;
- CSS Columns;
- Transformações 2D;
- Transições;
- Animações;
- Border-image;
- Múltiplos backgrounds;
- Fontes personalizadas;
- Responsividade;
- Configuração de impressão.

## Identidade visual

O site possui um estilo clean, delicado e minimalista, com inspiração em revistas digitais.

A identidade visual foi escolhida de acordo com meus gostos pessoais, utilizando uma paleta de cores composta por tons de rosa, amarelo manteiga e creme, além de estrelas como elementos decorativos.

### Paleta de cores

| Cor | Código hexadecimal |
| --- | --- |
| Rosa | #EE9DB8 |
| Rosa claro | #FAD5E1 |
| Amarelo manteiga | #F5E58C |
| Creme | #FFFDF5 |
| Marrom acinzentado | #493B40 |

## Estrutura do projeto

- `index.html` — Estrutura do site.
- `css/` — Arquivos de estilização.
- `images/` — Imagens do portfólio.
- `fonts/` — Fontes personalizadas.
- `certificados/` — Certificados dos cursos realizados.
- `README.md` — Documentação do projeto.

---

# Como executar o projeto no computador

## Método 1 — Abrindo diretamente no navegador

1. Acesse o repositório do projeto no GitHub.
2. Clique no botão verde `Code`.
3. Clique em `Download ZIP`.
4. Localize o arquivo baixado no computador.
5. Clique com o botão direito sobre o arquivo ZIP.
6. Selecione a opção `Extrair Tudo`.
7. Abra a pasta extraída.
8. Localize o arquivo `index.html`.
9. Clique duas vezes sobre ele para abrir o site no navegador.

Não é necessário instalar um banco de dados ou servidor para visualizar o projeto.

## Método 2 — Utilizando o Visual Studio Code

1. Instale o Visual Studio Code, caso ainda não possua, pelo endereço https://code.visualstudio.com/.
2. Abra o Visual Studio Code.
3. Clique em `File` e depois em `Open Folder`.
4. Selecione a pasta do portfólio.
5. Acesse a área de extensões, utilizando `Ctrl + Shift + X`.
6. Pesquise pela extensão `Live Server`.
7. Instale a extensão desenvolvida por Ritwick Dey.
8. Abra o arquivo `index.html`.
9. Clique com o botão direito sobre o arquivo.
10. Selecione `Open with Live Server`.

O site será aberto automaticamente no navegador.

Também é possível iniciar o Live Server clicando em `Go Live`, localizado na parte inferior do Visual Studio Code.

Esses métodos permitem visualizar o site localmente, mas não o disponibilizam publicamente na internet.

---

# Tutorial de deploy

## O que é deploy?

Deploy é o processo de disponibilizar um projeto na internet, permitindo que outras pessoas possam acessá-lo por meio de um endereço eletrônico.

Neste projeto, serão apresentados três métodos de publicação:

- GitHub Pages;
- Netlify — Deploy manual;
- Netlify — Deploy integrado ao GitHub.

Todos os métodos são compatíveis com sites estáticos desenvolvidos utilizando HTML, CSS e JavaScript.

Não é necessário realizar os três métodos. Escolha apenas aquele que melhor atende às suas necessidades.

---

# Método 1 — Deploy pelo GitHub Pages

O GitHub Pages é um serviço de hospedagem oferecido pelo GitHub, que permite publicar sites estáticos gratuitamente utilizando repositórios públicos.

## 1. Criando uma conta no GitHub

1. Abra um navegador, como o Google Chrome.
2. Acesse https://github.com/.
3. Clique em `Sign up`.
4. Informe seu endereço de e-mail.
5. Crie uma senha e um nome de usuário.
6. Siga as instruções apresentadas na tela.
7. Confirme seu endereço de e-mail.
8. Entre na sua conta.

Caso já possua uma conta, basta clicar em `Sign in` e realizar o login.

## 2. Preparando os arquivos

Antes de publicar o site, verifique se todos os arquivos estão organizados corretamente dentro da pasta do projeto.

Confira se:

- O arquivo principal se chama `index.html`;
- As imagens estão dentro da pasta `images`;
- O CSS está dentro da pasta `css`;
- As fontes estão dentro da pasta `fonts`;
- Os certificados estão dentro da pasta `certificados`;
- O arquivo `README.md` está na pasta principal;
- Todas as imagens, fontes e links estão funcionando.

IMPORTANTE: o site e os arquivos publicados serão públicos. Remova informações confidenciais, como RG, CPF, endereço residencial e documentos pessoais, antes de realizar o upload.

## 3. Criando um repositório

Um repositório é um espaço no GitHub utilizado para armazenar os arquivos de um projeto.

1. Entre na sua conta do GitHub.
2. Clique no símbolo `+`, localizado na parte superior da página.
3. Selecione `New repository`.
4. No campo `Repository name`, escreva `portfolio-pessoal`.
5. No campo `Description`, escreva uma breve descrição do projeto.
6. Selecione a opção `Public`.
7. Não adicione um README automaticamente, pois o projeto já possui esse arquivo.
8. Clique em `Create repository`.

O repositório será criado e estará pronto para receber os arquivos.

## 4. Enviando os arquivos para o GitHub

1. Abra o repositório criado.
2. Clique na opção `uploading an existing file`.

Caso o repositório já possua arquivos, clique em `Add file` e depois em `Upload files`.

3. Abra a pasta do projeto no explorador de arquivos do computador.
4. Selecione os arquivos e as pastas que estão dentro dela.
5. Arraste os itens selecionados para a área de upload do GitHub.
6. Aguarde o carregamento dos arquivos.
7. No campo de mensagem do commit, escreva `Adicionando arquivos do portfólio`.
8. Caso seja solicitado, escolha realizar o commit diretamente na branch `main`.
9. Clique em `Commit changes`.

Um commit é um registro das alterações realizadas no projeto.

Uma branch é uma linha de desenvolvimento do projeto. A branch `main` normalmente representa sua versão principal.

IMPORTANTE: não envie apenas o arquivo ZIP. Envie os arquivos e as pastas extraídos, mantendo sua organização original.

O arquivo `index.html` deve aparecer diretamente na página principal do repositório, e não dentro de outra pasta.

## 5. Configurando o GitHub Pages

1. Dentro do repositório, clique na aba `Settings`.
2. No menu lateral esquerdo, procure pela opção `Pages`.
3. Localize a seção `Build and deployment`.
4. Na opção `Source`, selecione `Deploy from a branch`.
5. Na opção `Branch`, selecione `main`.
6. Na opção de pasta, selecione `/ (root)`.
7. Clique em `Save`.

A configuração deverá ficar da seguinte maneira:

| Campo | Configuração |
| --- | --- |
| Source | Deploy from a branch |
| Branch | main |
| Folder | / (root) |

A opção `/ (root)` indica que os arquivos do site estão na raiz do repositório.

O GitHub iniciará automaticamente o processo de publicação do site.

## 6. Acessando o site publicado

1. Aguarde a conclusão do processo de publicação.
2. Atualize a página de configurações do GitHub Pages.
3. Verifique se apareceu uma mensagem informando que o site está publicado.
4. Clique em `Visit site` ou no endereço disponibilizado pelo GitHub.

O endereço seguirá o seguinte formato:

`https://nome-de-usuario.github.io/portfolio-pessoal/`

Substitua `nome-de-usuario` pelo nome de usuário da sua conta no GitHub.

Por exemplo:

`https://elisperin.github.io/portfolio-pessoal/`

Esse é um exemplo de endereço, considerando o nome de usuário e o nome do repositório utilizados neste tutorial.

Agora, qualquer pessoa poderá acessar o portfólio pela internet utilizando o endereço publicado.

## 7. Testando o funcionamento do site

Após a publicação, verifique se:

- A página inicial está sendo exibida corretamente;
- Os menus direcionam para as seções correspondentes;
- Todas as imagens aparecem;
- As fontes personalizadas estão funcionando;
- Os botões e links funcionam;
- Os certificados podem ser abertos;
- As animações estão funcionando;
- O botão de impressão funciona;
- O site pode ser acessado pelo celular.

## 8. Atualizando o site após o deploy

Caso seja necessário modificar alguma informação:

1. Abra o projeto no Visual Studio Code.
2. Realize as alterações desejadas.
3. Salve os arquivos utilizando `Ctrl + S`.
4. Acesse o repositório no GitHub.
5. Clique em `Add file` e depois em `Upload files`.
6. Envie os arquivos modificados, mantendo os mesmos nomes e caminhos originais.
7. Escreva uma mensagem descrevendo as alterações.
8. Clique em `Commit changes`.

Caso o arquivo esteja dentro de uma pasta, acesse a pasta correspondente no GitHub antes de realizar o upload.

O GitHub Pages publicará automaticamente as novas alterações.

Após a conclusão da publicação, atualize o site utilizando `Ctrl + F5`.

Não é necessário criar outro repositório nem configurar novamente o GitHub Pages.

---

# Método 2 — Deploy manual pelo Netlify

O Netlify é uma plataforma de hospedagem que permite publicar sites na internet, incluindo projetos desenvolvidos com HTML, CSS e JavaScript.

O deploy manual é recomendado para iniciantes, pois não exige conhecimentos sobre Git, GitHub ou comandos de terminal.

## 1. Criando uma conta no Netlify

1. Abra o navegador.
2. Acesse https://www.netlify.com/.
3. Clique em `Sign up`.
4. Escolha uma forma de cadastro, como e-mail ou conta do GitHub.
5. Preencha as informações solicitadas.
6. Confirme sua conta, caso seja necessário.
7. Acesse o painel principal do Netlify.

Caso já possua uma conta, basta realizar o login.

É possível utilizar o plano gratuito, respeitando seus limites de utilização.

## 2. Preparando o projeto

1. Localize a pasta do portfólio no computador.
2. Caso o projeto esteja compactado em ZIP, extraia todos os arquivos.
3. Abra o arquivo `index.html` no navegador.
4. Verifique se todas as imagens, fontes, estilos e links estão funcionando.
5. Certifique-se de que o arquivo `index.html` está diretamente na pasta principal do projeto.

A pasta deverá conter:

- `index.html`
- `css/`
- `images/`
- `fonts/`
- `certificados/`
- `README.md`

Antes de publicar, remova documentos originais e informações pessoais que não devem ficar disponíveis publicamente.

## 3. Publicando o site

1. Entre na sua conta do Netlify.
2. Acesse https://app.netlify.com/drop.
3. Localize a área destinada ao envio dos arquivos.
4. Abra o explorador de arquivos do computador.
5. Localize a pasta principal do portfólio.
6. Arraste a pasta inteira para a área de upload do Netlify.
7. Aguarde o envio dos arquivos e a conclusão da publicação.

Não é necessário configurar comandos de compilação, banco de dados ou servidor, pois o portfólio é um site estático.

## 4. Acessando o site publicado

Após a conclusão do deploy, o Netlify disponibilizará um endereço eletrônico para acessar o site.

O endereço terá um formato semelhante a:

`https://nome-do-projeto.netlify.app`

1. Clique no endereço disponibilizado.
2. Verifique se o site está funcionando corretamente.
3. Copie o endereço para compartilhá-lo com outras pessoas.

## 5. Personalizando o endereço do site

O Netlify pode gerar inicialmente um nome aleatório para o projeto.

Para personalizá-lo:

1. Acesse o projeto no painel do Netlify.
2. Entre nas configurações do projeto.
3. Localize a opção de alteração do nome do projeto ou domínio Netlify.
4. Escolha um novo nome, como `portfolio-elis-perin`.
5. Salve a alteração, caso o nome esteja disponível.

O endereço poderá ficar semelhante a:

`https://portfolio-elis-perin.netlify.app`

Não é necessário comprar um domínio personalizado.

## 6. Testando o funcionamento do site

Após a publicação, verifique se:

- A página inicial abre corretamente;
- Todas as imagens são exibidas;
- O CSS e as fontes estão funcionando;
- Os links do menu direcionam para as seções corretas;
- Os botões funcionam;
- Os certificados podem ser abertos;
- As animações são executadas;
- O botão de impressão funciona;
- O site pode ser acessado pelo celular.

## 7. Atualizando o site

Caso seja necessário modificar o portfólio:

1. Abra o projeto no Visual Studio Code.
2. Realize as alterações desejadas.
3. Salve todos os arquivos.
4. Acesse sua conta no Netlify.
5. Abra o projeto que já está publicado.
6. Entre na aba `Deploys`.
7. Localize a área de upload manual.
8. Arraste novamente a pasta completa do projeto atualizado.
9. Aguarde a conclusão da publicação.
10. Atualize o navegador utilizando `Ctrl + F5`.

Não é necessário criar outro projeto no Netlify. O endereço do site permanecerá o mesmo.

---

# Método 3 — Deploy pelo Netlify integrado ao GitHub

Esse método permite conectar um repositório do GitHub ao Netlify, fazendo com que as alterações enviadas ao repositório sejam publicadas automaticamente.

Diferentemente do deploy manual, não será necessário enviar novamente toda a pasta pelo Netlify sempre que uma alteração for realizada.

## 1. Preparando o repositório

1. Crie uma conta no GitHub, caso ainda não possua.
2. Crie um repositório para o portfólio.
3. Envie todos os arquivos e pastas do projeto.
4. Verifique se o arquivo `index.html` está na raiz do repositório.

Para realizar essa etapa, siga o tutorial de criação de repositório e envio de arquivos apresentado anteriormente neste README.

Não é necessário ativar o GitHub Pages para utilizar o Netlify.

## 2. Conectando o GitHub ao Netlify

1. Acesse https://app.netlify.com/.
2. Entre na sua conta.
3. Clique em `Add new project`.
4. Selecione `Import an existing project` ou a opção de importação pelo Git.
5. Escolha o GitHub como plataforma.
6. Autorize a conexão entre o GitHub e o Netlify.
7. Selecione o repositório `portfolio-pessoal`.

Caso o repositório não apareça, verifique se o Netlify possui autorização para acessá-lo no GitHub.

## 3. Configurando o deploy

Preencha as configurações da seguinte maneira:

| Campo | Configuração |
| --- | --- |
| Branch to deploy | main |
| Base directory | Deixar em branco |
| Build command | Deixar em branco |
| Publish directory | . |

O ponto (`.`) indica que os arquivos que serão publicados estão na raiz do repositório.

Como o projeto utiliza HTML e CSS, não é necessário utilizar um comando de compilação.

Após configurar:

1. Clique no botão de publicação (`Publish` ou `Deploy`).
2. Aguarde a conclusão do deploy.
3. Acesse o endereço disponibilizado pelo Netlify.
4. Verifique se o site publicado permite acesso público, caso haja alguma configuração de proteção de acesso ativada.

## 4. Acessando o site

Após a publicação, o Netlify disponibilizará um endereço semelhante a:

`https://nome-do-projeto.netlify.app`

Clique no endereço e verifique se todas as funcionalidades do portfólio estão funcionando corretamente.

Também é possível personalizar o endereço seguindo as instruções apresentadas no tutorial de deploy manual pelo Netlify.

## 5. Atualizando o site automaticamente

1. Abra o projeto no Visual Studio Code.
2. Realize as alterações desejadas.
3. Salve os arquivos.
4. Envie os arquivos atualizados para o repositório no GitHub, mantendo seus nomes e caminhos originais.
5. Realize o commit na branch `main`.

O Netlify identificará as alterações e realizará uma nova publicação automaticamente, desde que a publicação contínua esteja habilitada.

Não será necessário enviar novamente a pasta pelo Netlify.

Para acompanhar o andamento da publicação, acesse a aba `Deploys` no painel do projeto.

---

# Comparação entre os métodos de deploy

| Característica | GitHub Pages | Netlify manual | Netlify + GitHub |
| --- | --- | --- | --- |
| Necessita de uma conta no GitHub | Sim | Não | Sim |
| Necessita de uma conta no Netlify | Não | Sim | Sim |
| Necessita utilizar o terminal | Não | Não | Não |
| Atualização automática após commit | Sim | Não | Sim |
| Possui opção gratuita | Sim | Sim | Sim |
| Compatível com HTML e CSS | Sim | Sim | Sim |
| Nível de dificuldade | Fácil | Muito fácil | Fácil |

O Netlify manual é recomendado para pessoas que nunca realizaram um deploy, pois basta enviar a pasta do projeto para a plataforma.

O GitHub Pages e o Netlify integrado ao GitHub são boas opções para projetos que serão atualizados frequentemente.

---

# Possíveis erros e soluções — GitHub Pages

## Erro 404 — Página não encontrada

- Verifique se o arquivo principal se chama `index.html`.
- Confira se ele está na raiz do repositório.
- Verifique se o GitHub Pages está configurado corretamente.
- Confira na aba `Actions` se a publicação foi concluída.

## Imagens não aparecem

- Confira se as imagens foram enviadas para o GitHub.
- Verifique os caminhos utilizados no HTML.
- Confira se os nomes e extensões dos arquivos estão corretos.
- Verifique as letras maiúsculas e minúsculas dos nomes.
- Evite utilizar caminhos que apontem diretamente para arquivos do seu computador.

## O CSS não está funcionando

- Confira se a pasta `css` foi enviada corretamente.
- Verifique se o arquivo `style.css` está dentro dela.
- Confira se o caminho informado no HTML está correto.

## As fontes não aparecem

- Verifique se os arquivos das fontes foram enviados.
- Confira os nomes dos arquivos.
- Verifique os caminhos utilizados no `@font-face`.

## O site não foi atualizado

- Verifique se as alterações foram enviadas para a branch `main`.
- Confira o andamento da publicação na aba `Actions`.
- Atualize o navegador utilizando `Ctrl + F5`.

---

# Possíveis erros e soluções — Netlify

## Erro 404 — Página não encontrada

- Verifique se o arquivo principal se chama `index.html`.
- Confira se foi enviada a pasta correta.
- Verifique se o arquivo `index.html` está na raiz da pasta publicada.
- Caso esteja utilizando o GitHub, confira o campo `Publish directory`.

## Imagens ou estilos não aparecem

- Verifique se todas as pastas foram enviadas.
- Confira os caminhos utilizados no HTML e no CSS.
- Verifique os nomes e extensões dos arquivos.
- Confira as letras maiúsculas e minúsculas.
- Evite utilizar caminhos que apontem diretamente para arquivos do seu computador.

## As fontes não aparecem

- Verifique se a pasta `fonts` foi enviada corretamente.
- Confira se os nomes das fontes correspondem aos caminhos informados no CSS.
- Verifique a configuração do `@font-face`.

## Alterações não aparecem no site

- Verifique se foi realizado um novo deploy.
- Confira o status da publicação na aba `Deploys`.
- Caso esteja utilizando o GitHub, verifique se foi realizado o commit na branch correta.
- Atualize o navegador utilizando `Ctrl + F5`.

## Outras pessoas não conseguem acessar o site

- Verifique se o deploy foi concluído.
- Confira se o endereço compartilhado está correto.
- Verifique se o site possui acesso público e não está protegido por senha.

---

# Documentação de apoio

## Visual Studio Code

- [Site oficial do Visual Studio Code](https://code.visualstudio.com/)
- [Extensão Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

## GitHub e GitHub Pages

- [Site oficial do GitHub](https://github.com/)
- [Documentação do GitHub Pages](https://docs.github.com/pt/pages)
- [Como configurar o GitHub Pages](https://docs.github.com/pt/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
- [Como enviar arquivos para um repositório](https://docs.github.com/pt/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

## Netlify

- [Site oficial do Netlify](https://www.netlify.com/)
- [Netlify Drop](https://app.netlify.com/drop)
- [Documentação do Netlify](https://docs.netlify.com/)
- [Publicação manual](https://docs.netlify.com/deploy/create-deploys/)
- [Publicação pelo repositório](https://docs.netlify.com/start/quickstarts/deploy-from-repository/)

---

# Autora

**Elis Perin**

Estudante do SESI e SENAI — Desenvolvimento de Sistemas.

- [GitHub](https://github.com/elisperin)
- [LinkedIn](https://www.linkedin.com/in/elis-perin-campos-330818344/)

Projeto desenvolvido em 2026, com auxílio de Inteligência Artificial na organização, estruturação e revisão do código.

---

*"Forever young."* ✧
