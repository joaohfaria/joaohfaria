# João Henrique

Trabalho numa oficina mecânica em Poços de Caldas e estudo Análise e Desenvolvimento de Sistemas. O primeiro sistema que coloquei no ar nasceu de um problema de lá: o agendamento, que é feito pelo telefone e anotado no caderno.

Desenvolvo para web com Python no back-end e estou caminhando para o fullstack.

## O que já uso

- **Python** e **Flask**: rotas, templates, sessões e Blueprints
- **PostgreSQL**: consultas parametrizadas, um banco para desenvolvimento e outro para produção
- **JavaScript**: `fetch` e atualização da página sem recarregar
- **pytest**: testes automatizados com fixtures
- **Git**, **GitHub** e deploy no **Render**

## Estudando agora

- JavaScript mais a fundo
- React, em seguida

## Projetos

### Agendamento SubSolo · no ar

[Site no ar](https://agendamento-subsolo.onrender.com) · [Código](https://github.com/joaohfaria/agendamento-dev)

Sistema de agendamento para a SubSolo, uma oficina fictícia com as regras da oficina onde eu trabalho. O cliente escolhe o dia pelo celular e só vê os horários que ainda estão livres. O funcionário entra com login, acompanha a agenda e marca cada serviço como aguardando, em andamento ou pronto.

As regras vieram do dia a dia de uma oficina de verdade: não abre no fim de semana, não atende no horário de almoço, não cabem dois carros no mesmo horário. O servidor confere tudo isso de novo no momento do agendamento, mesmo com o JavaScript já escondendo os horários ocupados.

O que mais me ensinou foi o que deu errado. Um `database is locked` em produção. A migração de SQLite para PostgreSQL, quando descobri que o servidor apagava o banco a cada reinício. Um deploy que ficou 15 minutos travado esperando um banco que não respondia. Cada um desses está explicado nas decisões técnicas do README do projeto.

`Python` `Flask` `PostgreSQL` `JavaScript` `pytest` `Render`

### DevManager

Gerenciador de tarefas em linha de comando, feito em Python. As tarefas têm título, descrição, prioridade e status, e ficam salvas num arquivo JSON.

No começo, tudo ficava só na memória. Quando percebi que as tarefas sumiam ao fechar o programa, implementei a persistência em JSON, e foi assim que aprendi manipulação de arquivos e tratamento de erros na prática.

## Próximos passos

- React
- Um segundo projeto com a API em Flask e o front-end separado

