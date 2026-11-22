# Arquitetura da Aplicação

## 1. Visão geral

A aplicação **Gestão de Festivais** foi desenvolvida em Python e funciona através da consola.

A sua arquitetura é modular, permitindo separar as diferentes funcionalidades em ficheiros independentes.

O ficheiro `main.py` funciona como ponto de entrada da aplicação, apresentando o menu principal e encaminhando as opções escolhidas pelo utilizador para os respetivos módulos.

## 2. Organização da aplicação

A aplicação está organizada em três componentes principais:

**Interface de consola**

O ficheiro `main.py` apresenta as opções disponíveis e recebe as escolhas do utilizador através da função `input()`.

**Lógica da aplicação**

Os módulos Python implementam as funcionalidades de gestão dos eventos, participantes, bilhetes, fornecedores e indicadores financeiros.

**Persistência dos dados**

Os ficheiros `dados.py` e `dados_bilhetes.py` disponibilizam funções para carregar e guardar informação em ficheiros JSON.

## 3. Esquema de funcionamento

O funcionamento geral da aplicação pode ser representado da seguinte forma:

```text
                  UTILIZADOR
                      |
                      v
                   main.py
                      |
          Escolha de uma opção
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Eventos     Bilhetes    Financeiro
          |           |           |
          v           v           v
    criar_eventos  registar_    receita.py
    editar_eventos bilhetes.py  despesas.py
    eliminar_eventos            resumo_financeiro.py
          |           |           |
          +-----------+-----------+
                      |
                      v
              Armazenamento JSON
             eventos.json
             bilhetes.json
```

Este esquema representa uma visão simplificada da aplicação. Os módulos também podem reutilizar funções de outros módulos.

## 4. Funcionamento do menu principal

O programa é iniciado através do comando:

```bash
python main.py
```

O menu principal é apresentado num ciclo `while True`, permitindo realizar várias operações sem reiniciar a aplicação.

O utilizador escolhe uma opção através de `input()`.

A escolha é analisada através de condições `if`, `elif` e `else`, que encaminham a execução para a função correspondente.

Quando é selecionada a opção `0`, o programa termina.

## 5. Comunicação entre módulos

A comunicação entre os ficheiros Python é realizada através de importações.

Por exemplo:

```python
from registar_bilhetes import registar_bilhetes
```

Esta instrução permite que o `main.py` utilize a função de registo de bilhetes.

O módulo `registar_bilhetes.py`, por sua vez, utiliza funções de `dados_bilhetes.py` para guardar as vendas.

Desta forma, cada módulo fica responsável por uma parte específica da aplicação.

## 6. Reutilização de funções

O projeto procura reutilizar funções já existentes para evitar a duplicação de código.

Por exemplo, o módulo `resumo_eventos.py` utiliza funções de outros módulos para apresentar:

- Informações gerais do evento.
- Número de participantes inscritos.
- Lugares disponíveis.
- Quantidade de bilhetes vendidos.
- Receitas obtidas.
- Despesas registadas.
- Lucro estimado.
- Número de fornecedores associados.

Esta abordagem facilita a manutenção e torna o código mais organizado.

## 7. Persistência dos dados

Os dados são mantidos em listas e dicionários durante a execução da aplicação.

A informação é guardada em ficheiros JSON para poder ser recuperada em execuções posteriores.

O módulo `dados.py` é responsável por operações de leitura e escrita dos eventos e fornecedores.

O módulo `dados_bilhetes.py` é responsável pelas vendas de bilhetes.

A utilização de ficheiros JSON permite guardar os dados sem necessidade de instalar um sistema de gestão de bases de dados.

## 8. Vantagens da arquitetura modular

A estrutura modular apresenta várias vantagens:

- Facilita a divisão do trabalho entre os elementos da equipa.
- Permite desenvolver funcionalidades em ramos Git separados.
- Melhora a legibilidade e organização do código.
- Facilita a identificação e correção de erros.
- Promove a reutilização de funções.
- Simplifica a manutenção e a evolução da aplicação.

Esta organização foi importante para o desenvolvimento colaborativo realizado ao longo do projeto.