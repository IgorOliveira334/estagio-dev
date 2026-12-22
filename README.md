# EstágioDev — Portal demonstrativo de vagas de estágio

O **EstágioDev** é um projeto Front-End que simula a experiência de um portal de oportunidades de estágio na área de Tecnologia da Informação. A aplicação reúne páginas de apresentação de vagas, cadastro e login demonstrativo, utilizando recursos do próprio navegador para armazenar dados de teste.

O projeto foi desenvolvido com HTML, CSS e JavaScript para praticar construção de interfaces, formulários, manipulação do DOM, consumo de API e armazenamento local.

## Funcionalidades

- Página inicial com apresentação de oportunidades e navegação.
- Formulário de cadastro com campos de identificação e endereço.
- Consulta de endereço a partir do CEP usando a API ViaCEP.
- Validação básica de campos e confirmação de senha no formulário.
- Tela de login demonstrativa.
- Exibição de informações do usuário nas páginas de acesso.
- Persistência de informações de demonstração por meio de `localStorage`.
- Páginas HTML separadas para os estados e áreas da experiência.

> O projeto é uma demonstração de Front-End. As vagas apresentadas e o fluxo de autenticação não constituem um serviço real de recrutamento.

## Tecnologias e recursos

| Tecnologia/recurso | Utilização |
| --- | --- |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização e adaptação visual |
| JavaScript | Eventos, validações e manipulação do DOM |
| Bootstrap | Componentes e layout utilizados na interface |
| Bootstrap Icons | Ícones |
| Google Fonts | Tipografia |
| ViaCEP | Consulta externa de endereço por CEP |
| Web Storage API | Armazenamento local no navegador |

## Estrutura do projeto

```text
estagio-dev/
├── css/              # Folhas de estilo das páginas
├── img/              # Imagens e recursos visuais
├── index.html        # Ponto de entrada para hospedagem estática
├── cadastro.html     # Formulário de cadastro
├── home.html         # Página inicial
├── login.html        # Tela de login
├── logado.html       # Páginas da área após o acesso
├── logado2.html
├── logado3.html
├── script.js         # Eventos, validações e armazenamento
└── README.md
```

## Como executar

O projeto utiliza arquivos estáticos e não exige instalação de dependências de backend.

1. Clone o repositório:

   ```bash
   git clone https://github.com/IgorOliveira334/estagio-dev.git
   ```

2. Entre na pasta:

   ```bash
   cd estagio-dev
   ```

3. Abra `index.html` no navegador (ou `home.html`). Para uma experiência de desenvolvimento mais prática, utilize um servidor local, como a extensão Live Server do Visual Studio Code.

A consulta de CEP exige conexão com a internet e depende da disponibilidade da API ViaCEP. O arquivo `index.html` é o ponto de entrada recomendado para publicação estática.

### Publicar com GitHub Pages

1. Abra **Settings** do repositório no GitHub.
2. Entre em **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/ (root)` e salve.
5. Aguarde a publicação e use o endereço informado na seção **Pages**.

Como o projeto é estático, não é necessário configurar um comando de build.

## Armazenamento e segurança

As informações de demonstração são armazenadas no `localStorage` do navegador. Isso significa que os dados permanecem no navegador e no dispositivo em que foram gravados; não existe, neste fluxo, autenticação centralizada em um servidor ou banco de dados remoto.

**Não utilize senhas reais ou informações pessoais sensíveis.** O armazenamento de senhas em `localStorage` não é apropriado para autenticação de produção. Uma aplicação real deve validar credenciais no servidor, armazenar senhas com hash seguro e implementar gerenciamento de sessão e proteção contra ataques comuns.

## Conceitos praticados

- Estruturação semântica com HTML.
- Estilização e organização de páginas com CSS.
- Eventos e manipulação do DOM com JavaScript.
- Validação de formulários.
- Consumo de uma API REST para consulta de CEP.
- Persistência local com Web Storage API.
- Organização de múltiplas páginas em um projeto Front-End.

## Autor

**Igor Oliveira**

- [GitHub](https://github.com/IgorOliveira334)
- [LinkedIn](https://www.linkedin.com/in/igor-oliveira-15b949320/)
- [E-mail](mailto:igor.oliveira7780@gmail.com)
