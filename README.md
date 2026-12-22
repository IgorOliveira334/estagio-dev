# EstágioDev — Portal de oportunidades de estágio em TI

O **EstágioDev** é um projeto de portfólio Front-End que apresenta a experiência visual de um portal de oportunidades de estágio na área de Tecnologia da Informação.

O projeto reúne páginas de apresentação, cadastro, login e consulta de vagas. Os anúncios exibidos foram incluídos a partir de oportunidades e links de empresas/portais de recrutamento; a disponibilidade pode mudar ou encerrar sem aviso. **O EstágioDev não é o responsável pelos processos seletivos e não recebe candidaturas.**

## Objetivos do projeto

- Construir uma interface clara e responsiva para desktop e dispositivos móveis.
- Organizar a navegação entre página inicial, cadastro, login e área de oportunidades.
- Praticar manipulação do DOM, eventos e validação de formulários.
- Demonstrar persistência de dados no navegador.
- Apresentar uma aplicação estática, simples de executar e revisar como projeto de portfólio.

## Funcionalidades

- Página inicial com apresentação do EstágioDev.
- Cadastro de usuário com validação de campos e confirmação de senha.
- Consulta de endereço pelo CEP usando a API ViaCEP.
- Login simulado com dados armazenados no navegador.
- Área de oportunidades dividida em três páginas, com links para anúncios e portais de recrutamento.
- Exibição do nome cadastrado e encerramento da sessão demonstrativa.

> **Atenção sobre as vagas:** os links levam aos sites externos indicados em cada anúncio. Antes de se candidatar, confira no portal de origem se a vaga continua aberta e confirme título, localidade, modalidade, bolsa/salário, horário, idade mínima e requisitos. Uma data exibida no projeto não garante que o processo seletivo ainda esteja recebendo candidaturas.

## Tecnologias e recursos

| Tecnologia/recurso | Utilização |
| --- | --- |
| HTML5 | Estrutura e semântica das páginas |
| CSS3 | Identidade visual, componentes e responsividade |
| JavaScript | Eventos, validações e manipulação do DOM |
| Bootstrap 5 | Grid, componentes e adaptação de layout |
| Bootstrap Icons | Ícones da interface |
| Google Fonts | Tipografia |
| ViaCEP | Consulta de endereço pelo CEP |
| Web Storage API | Persistência local dos dados de demonstração |

## Estrutura do projeto

```text
estagio-dev/
├── css/              # Estilos das páginas
├── img/              # Imagens e recursos visuais
├── index.html        # Página inicial
├── home.html         # Página inicial
├── cadastro.html     # Formulário de cadastro
├── login.html        # Tela de login
├── logado.html       # Oportunidades — página 1
├── logado2.html      # Oportunidades — página 2
├── logado3.html      # Oportunidades — página 3
├── script.js         # Validações, eventos e armazenamento
└── README.md
```

## Como visualizar

Não é necessário instalar dependências de backend ou configurar banco de dados.

1. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/IgorOliveira334/estagio-dev.git
   ```
2. Abra a pasta do projeto.
3. Abra o arquivo `index.html` em um navegador. Também é possível usar a extensão Live Server no Visual Studio Code para executar os arquivos por um servidor local.

A consulta de CEP depende de conexão com a internet e da disponibilidade da API ViaCEP. Os demais fluxos principais são executados no próprio navegador.

## Observações sobre dados e segurança

Este projeto é exclusivamente demonstrativo. Os dados de cadastro ficam no `localStorage` do navegador e a sessão simulada utiliza `sessionStorage`. Não existe autenticação em servidor, banco de dados remoto ou proteção real de páginas.

O formulário armazena dados informados no navegador, inclusive a senha de demonstração. **Use somente dados fictícios para testar: não informe senhas reais, documentos, endereço residencial ou outras informações pessoais.** Armazenar senhas em `localStorage` não é seguro e não deve ser usado em aplicações de produção. Um sistema real precisaria de autenticação no servidor, armazenamento seguro de credenciais e controles adicionais de segurança.

## Competências demonstradas

- Estruturação de páginas com HTML semântico.
- Criação de layouts responsivos com CSS e Bootstrap.
- Manipulação do DOM e tratamento de eventos com JavaScript.
- Validação de formulários no navegador.
- Consumo de uma API REST para consulta de CEP.
- Uso de Web Storage para persistência local.
- Organização de um projeto Front-End com múltiplas páginas.

## Autor

**Igor Oliveira**

- [GitHub](https://github.com/IgorOliveira334)
- [LinkedIn](https://www.linkedin.com/in/igor-oliveira-15b949320/)
