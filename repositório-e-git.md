# Repositório e Git

## 1. Repositório do projeto

O projeto **Gestão de Festivais** está alojado no GitHub, permitindo que os elementos da equipa desenvolvam funcionalidades, partilhem código e acompanhem as alterações realizadas.

**Repositório:** https://github.com/ocsav29/gestao_de_festivais

O Git é utilizado para controlar as versões do código, enquanto o GitHub permite gerir o repositório remoto, os ramos, os Issues e os Pull Requests.

## 2. Clonar o repositório

Para obter uma cópia do projeto no computador, utiliza-se o comando:

```bash
git clone https://github.com/ocsav29/gestao_de_festivais.git
```

Depois, é necessário entrar na pasta do projeto:

```bash
cd gestao_de_festivais
```

## 3. Organização dos ramos

O desenvolvimento é organizado através de ramos (*branches*).

O ramo `main` contém a versão principal da aplicação. As novas funcionalidades são desenvolvidas em ramos próprios, evitando alterações diretas ao código principal.

Alguns exemplos de ramos utilizados no projeto:

- `criar-eventos` — criação de eventos.
- `consultar-eventos` — consulta de eventos.
- `registar-bilhetes` — registo de vendas de bilhetes.
- `registar-despesas` — registo de despesas.
- `resumo-eventos` — consulta do resumo geral dos eventos.

Para criar um novo ramo:

```bash
git switch -c nome-do-ramo
```

Para verificar o ramo atual:

```bash
git branch --show-current
```

## 4. Registar alterações

Durante o desenvolvimento, as alterações são guardadas através de commits.

Para consultar o estado dos ficheiros:

```bash
git status
```

Para selecionar os ficheiros alterados:

```bash
git add nome_do_ficheiro.py
```

Para criar um commit:

```bash
git commit -m "feat: implementar nova funcionalidade"
```

Para enviar as alterações para o GitHub:

```bash
git push
```

As mensagens dos commits devem descrever as alterações realizadas.

## 5. Atualizar o projeto

Para obter as alterações mais recentes do repositório remoto:

```bash
git fetch origin
```

Para atualizar o ramo principal local:

```bash
git switch main
git pull --ff-only origin main
```

Antes de integrar alterações no projeto, a equipa deve verificar se existem conflitos com o código dos restantes elementos.

## 6. Pull Requests

Depois de desenvolver e testar uma funcionalidade, é criado um Pull Request no GitHub.

O Pull Request permite comparar as alterações de um ramo com o ramo principal e submetê-las para revisão.

O processo de integração seguido pela equipa consiste em:

1. Desenvolver a funcionalidade num ramo próprio.
2. Realizar testes.
3. Criar commits e enviar as alterações para o GitHub.
4. Abrir um Pull Request para o ramo `main`.
5. Rever as alterações e resolver eventuais conflitos.
6. Integrar o código no ramo principal através de um merge.

## 7. Desenvolvimento colaborativo

A equipa é constituída por Vasco Silva, Tomás Cruz e Miguel Palma.

O trabalho é distribuído entre os elementos através de tarefas, permitindo desenvolver diferentes funcionalidades de forma paralela.

O Trello é utilizado para organizar e acompanhar o desenvolvimento, seguindo princípios das metodologias Agile/Scrum.

O GitHub permite manter o histórico das contribuições individuais e facilitar a integração do trabalho realizado por cada elemento.