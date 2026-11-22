<html>
<body>
<!--StartFragment--><h1><span>Estrutura do Projeto</span></h1><h2><span>1. Organização geral</span></h2><p><span>A aplicação </span><strong><span>Gestão de Festivais</span></strong><span> foi desenvolvida em Python, utilizando uma estrutura modular, em que as diferentes funcionalidades estão organizadas em ficheiros separados.</span></p><p><span>Esta organização facilita a manutenção do código, a divisão de tarefas entre os elementos da equipa e o desenvolvimento colaborativo.</span></p><p><span>O programa funciona exclusivamente através da consola, sem recorrer a interfaces gráficas ou frameworks web.</span></p><h2><span>2. Estrutura dos ficheiros</span></h2><p><span>Os principais ficheiros do projeto são:</span></p>
Ficheiro | Função
-- | --
main.py | Contém o menu principal e permite aceder às funcionalidades da aplicação.
criar_eventos.py | Permite criar novos eventos e validar os dados introduzidos.
editar_eventos.py | Permite alterar informações de eventos existentes.
eliminar_eventos.py | Permite eliminar eventos registados.
dados.py | Contém funções para carregar e guardar dados em JSON.
participantes.py | Permite registar participantes e consultar a ocupação dos eventos.
registar_bilhetes.py | Permite registar bilhetes vendidos e calcular o valor de cada venda.
dados_bilhetes.py | Guarda e carrega os registos de vendas de bilhetes.
receita.py | Calcula a quantidade de bilhetes vendidos e as receitas.
despesas.py | Permite registar despesas associadas aos eventos.
orcamento.py | Permite consultar o orçamento e as despesas dos eventos.
resumo_financeiro.py | Calcula despesas, receitas e lucro estimado.
resumo_eventos.py | Apresenta os principais indicadores de um evento.
fornecedores.py | Permite registar fornecedores.
associar_fornecedores.py | Permite associar fornecedores a eventos e consultar essas associações.

<h2><span>3. Funcionamento da aplicação</span></h2><p><span>O ficheiro </span><code><span>main.py</span></code><span> é o ponto de entrada da aplicação.</span></p><p><span>Quando o programa é executado, apresenta um menu com várias opções. Cada opção chama uma função definida num dos módulos do projeto.</span></p><p><span>Por exemplo, quando o utilizador escolhe registar bilhetes vendidos, o </span><code><span>main.py</span></code><span> chama a função </span><code><span>registar_bilhetes()</span></code><span> do ficheiro </span><code><span>registar_bilhetes.py</span></code><span>.</span></p><p><span>Esta função utiliza as funções de </span><code><span>dados_bilhetes.py</span></code><span> para guardar os registos das vendas.</span></p><p><span>O mesmo princípio é utilizado nas restantes funcionalidades.</span></p><h2><span>4. Organização modular</span></h2><p><span>A utilização de diferentes módulos permite:</span></p><ul><li><p><span>Separar as responsabilidades de cada funcionalidade.</span></p></li><li><p><span>Facilitar a leitura e compreensão do código.</span></p></li><li><p><span>Reutilizar funções já desenvolvidas.</span></p></li><li><p><span>Reduzir a duplicação de código.</span></p></li><li><p><span>Permitir que vários elementos trabalhem em funcionalidades diferentes.</span></p></li><li><p><span>Facilitar os testes e a manutenção da aplicação.</span></p></li></ul><h2><span>5. Ficheiros de armazenamento</span></h2><p><span>A aplicação utiliza ficheiros JSON para guardar os dados de forma persistente.</span></p><p><span>Entre os ficheiros de armazenamento utilizados encontram-se:</span></p><ul><li><p><code><span>eventos.json</span></code><span> — guarda as informações dos eventos.</span></p></li><li><p><code><span>bilhetes.json</span></code><span> — guarda os registos de vendas de bilhetes.</span></p></li></ul><p><span>As operações de leitura e escrita são realizadas através de funções Python próprias.</span></p><p><span>A utilização de JSON permite manter os dados disponíveis mesmo depois de encerrar a aplicação.</span></p><h2><span>6. Execução do programa</span></h2><p><span>Para executar a aplicação, é necessário abrir um terminal na pasta principal do projeto e utilizar o comando:</span></p><pre><code><span>python main.py</span></code></pre><p><span>Depois de iniciar o programa, o utilizador pode escolher as diferentes funcionalidades através do menu apresentado na consola.</span></p><!--EndFragment-->
</body>
</html>