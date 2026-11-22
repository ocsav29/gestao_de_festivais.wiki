<html>
<body>
<!--StartFragment--><h1><span>Estruturas de Dados</span></h1><h2><span>1. Organização dos dados</span></h2><p><span>A aplicação Gestão de Festivais utiliza principalmente </span><strong><span>listas e dicionários Python</span></strong><span> para organizar a informação.</span></p><p><span>Os dados são armazenados em ficheiros JSON, permitindo que continuem disponíveis após o encerramento do programa.</span></p><h2><span>2. Estrutura dos eventos</span></h2><p><span>Cada evento é representado por um dicionário Python com os seguintes campos:</span></p>
Campo | Descrição | Tipo
-- | -- | --
id | Identificador único do evento | String
nome | Nome do evento | String
descricao | Descrição do evento | String
local | Local de realização | String
data | Data no formato DD/MM/AAAA | String
capacidade | Número máximo de pessoas | Inteiro
orcamento | Orçamento previsto | Float

<p><span>Exemplo:</span></p><pre><code><span>venda = {
    "id_evento": "abc123",
    "quantidade": 10,
    "preco_unitario": 15.0,
    "total": 150.0
}</span></code></pre><p><span>A associação entre a venda e o evento é realizada através do campo </span><code><span>id_evento</span></code><span>.</span></p><h2><span>5. Estrutura das despesas</span></h2><p><span>As despesas são armazenadas na lista </span><code><span>evento["despesas"]</span></code><span>.</span></p><p><span>Cada despesa contém a categoria, a descrição e o valor.</span></p><pre><code><span>despesa = {
    "categoria": "Som",
    "descricao": "Aluguer de equipamentos",
    "valor": 300.0
}</span></code></pre><p><span>O total das despesas é calculado através da soma dos valores registados.</span></p><h2><span>6. Estrutura dos fornecedores</span></h2><p><span>Os fornecedores são representados por dicionários com informações como:</span></p><ul><li><p><code><span>id</span></code><span> — identificador único.</span></p></li><li><p><code><span>nome</span></code><span> — nome do fornecedor.</span></p></li><li><p><code><span>contacto</span></code><span> — contacto do fornecedor.</span></p></li><li><p><code><span>tipo_servico</span></code><span> — tipo de serviço prestado.</span></p></li><li><p><code><span>informacoes</span></code><span> — informações adicionais.</span></p></li></ul><p><span>Cada evento mantém uma lista </span><code><span>evento["fornecedores"]</span></code><span>, que contém os IDs dos fornecedores associados.</span></p><p><span>Esta organização permite relacionar fornecedores e eventos sem duplicar os dados completos de cada fornecedor.</span></p><h2><span>7. Armazenamento em JSON</span></h2><p><span>A aplicação utiliza o módulo </span><code><span>json</span></code><span> do Python para guardar e carregar dados.</span></p><p><span>Os principais ficheiros são:</span></p><ul><li><p><code><span>eventos.json</span></code><span> — informações dos eventos, incluindo dados associados.</span></p></li><li><p><code><span>bilhetes.json</span></code><span> — registos de vendas de bilhetes.</span></p></li></ul><p><span>As funções </span><code><span>carregar_eventos()</span></code><span> e </span><code><span>guardar_eventos()</span></code><span> são responsáveis pela leitura e gravação dos eventos.</span></p><p><span>As funções </span><code><span>carregar_bilhetes()</span></code><span> e </span><code><span>guardar_bilhetes()</span></code><span> desempenham a mesma função para as vendas de bilhetes.</span></p><p><span>Este sistema permite guardar informação de forma persistente sem utilizar uma base de dados relacional.</span></p><h2><span>8. Validação dos dados</span></h2><p><span>A aplicação utiliza validações para reduzir erros durante a introdução de informação.</span></p><p><span>Entre as regras implementadas encontram-se:</span></p><ul><li><p><span>Nome, descrição e local dos eventos não podem ficar vazios.</span></p></li><li><p><span>A capacidade de um evento deve ser superior a zero.</span></p></li><li><p><span>O orçamento não pode ser negativo.</span></p></li><li><p><span>A data deve respeitar o formato DD/MM/AAAA e corresponder a uma data válida.</span></p></li><li><p><span>A quantidade de bilhetes vendidos deve ser um número inteiro positivo.</span></p></li><li><p><span>O preço dos bilhetes não pode ser negativo.</span></p></li><li><p><span>A inscrição de participantes respeita a capacidade máxima do evento.</span></p></li></ul><p><span>Estas validações ajudam a manter a consistência dos dados.</span></p><!--EndFragment-->
</body>
</html>