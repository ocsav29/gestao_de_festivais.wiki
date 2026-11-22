# Guia de Desenvolvimento

## 1. Introdução

Este guia apresenta os procedimentos utilizados no desenvolvimento colaborativo da aplicação **Gestão de Festivais**, realizada no âmbito da unidade curricular de Ambientes de Desenvolvimento Colaborativo da Universidade do Algarve.

O objetivo é facilitar a instalação, execução, manutenção e evolução do projeto.

## 2. Requisitos

Para executar e desenvolver a aplicação, são necessárias as seguintes ferramentas:

- **Python 3** — linguagem utilizada no desenvolvimento.
- **Git** — sistema de controlo de versões.
- **Visual Studio Code** — editor de código recomendado.
- **GitHub** — plataforma utilizada para colaboração e armazenamento do repositório.

A aplicação funciona através da consola e utiliza módulos da biblioteca padrão do Python, incluindo `json`, `pathlib` e `uuid`.

## 3. Clonar o repositório

Para descarregar o projeto, abrir um terminal e executar:

```bash
git clone https://github.com/ocsav29/gestao_de_festivais.git
```

Depois, entrar na pasta:

```bash
cd gestao_de_festivais
```

Para abrir o projeto no Visual Studio Code:

```bash
code .
```

## 4. Executar a aplicação

Na pasta principal do projeto, executar:

```bash
python main.py
```

O programa apresenta um menu na consola, permitindo selecionar as funcionalidades disponíveis.

Para terminar a aplicação, selecionar a opção `0`.

Em alguns sistemas, o comando de execução pode ser `python3 main.py`.

## 5. Desenvolver uma nova funcionalidade

Antes de iniciar uma tarefa, recomenda-se atualizar o ramo principal:

```bash
git switch main
git pull --ff-only origin main
```

Depois, criar um ramo específico:

```bash
git switch -c nome-da-funcionalidade
```

As alterações devem ser desenvolvidas e testadas nesse ramo, evitando modificar diretamente o `main`.

Sempre que possível, as novas funcionalidades devem ser organizadas em módulos Python próprios.

## 6. Commits e Push

Durante o desenvolvimento, as alterações devem ser registadas através de commits com mensagens claras.

Verificar os ficheiros alterados:

```bash
git status
```

Adicionar os ficheiros pretendidos:

```bash
git add nome_do_ficheiro.py
```

Criar um commit:

```bash
git commit -m "feat: implementar funcionalidade"
```

Publicar um novo ramo:

```bash
git push -u origin nome-da-funcionalidade
```

Nos pushes seguintes, normalmente basta executar:

```bash
git push
```

É importante selecionar apenas os ficheiros relacionados com a tarefa e evitar incluir dados de teste desnecessários.

## 7. Testar o código

Antes de criar um Pull Request, a funcionalidade deve ser testada.

Os testes manuais devem incluir, sempre que aplicável:

- Utilização de dados válidos.
- Introdução de dados inválidos.
- Verificação de listas vazias.
- Seleção de eventos inexistentes.
- Confirmação dos cálculos realizados.
- Verificação da gravação e leitura dos ficheiros JSON.
- Confirmação de que o programa regressa corretamente ao menu.

Os módulos também podem ser testados individualmente, utilizando dados fictícios, sem alterar os dados reais da aplicação.

## 8. Pull Requests e revisão

Depois de concluir uma funcionalidade:

1. Enviar os commits para o GitHub.
2. Abrir um Pull Request com destino ao ramo `main`.
3. Escrever um título e uma descrição das alterações.
4. Indicar os testes realizados.
5. Solicitar a revisão dos colegas.
6. Resolver eventuais conflitos.
7. Integrar a funcionalidade no ramo principal após a revisão.

Este processo permite manter o histórico das contribuições e reduzir problemas de integração.

## 9. Resolução de conflitos

Os conflitos podem surgir quando vários elementos alteram as mesmas linhas de um ficheiro, por exemplo, o menu principal em `main.py`.

Para obter as alterações mais recentes:

```bash
git fetch origin
```

Para juntar o ramo principal ao ramo de desenvolvimento:

```bash
git merge origin/main
```

Se surgirem conflitos, é necessário analisar as versões apresentadas pelo Git e manter as alterações necessárias de ambas.

Depois de resolver e testar o código, os ficheiros corrigidos devem ser adicionados e o merge concluído através de um commit.

## 10. Documentação do código

As funções devem incluir docstrings que expliquem:

- O objetivo da função.
- Os parâmetros recebidos.
- O valor devolvido, quando aplicável.

Exemplo:

```python
def contar_participantes(evento):
    """
    Conta os participantes inscritos num evento.

    Parâmetros:
        evento (dict): evento a consultar.

    Devolve:
        int: número de participantes inscritos.
    """
    return len(evento.get("participantes", []))
```

Os comentários devem explicar partes relevantes da lógica, evitando repetir informações óbvias.

## 11. Organização colaborativa

O projeto é desenvolvido por Vasco Silva, Tomás Cruz e Miguel Palma.

A equipa utiliza o Trello para organizar as tarefas e acompanhar o desenvolvimento, seguindo princípios Agile/Scrum.

Cada elemento desenvolve as funcionalidades atribuídas, utilizando ramos próprios e contribuindo para o repositório partilhado no GitHub.

A combinação de Git, GitHub, documentação e divisão de responsabilidades permite manter o projeto organizado e facilitar a colaboração entre os elementos.