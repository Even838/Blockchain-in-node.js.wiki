## Importando o módulo crypto:
O código começa importando o módulo crypto do Node.js. Esse módulo fornece várias funções de criptografia, incluindo a função de hash SHA-256.

## Função SHA256:

A função SHA256 é definida para calcular o hash SHA-256 de uma mensagem (ou dados). Ela recebe uma mensagem como entrada e retorna o hash correspondente em formato hexadecimal.
O método createHash("sha256") cria um objeto hash usando o algoritmo SHA-256.
O método update(message) atualiza o hash com a mensagem fornecida.
O método digest("hex") retorna o hash final em formato hexadecimal.
Classe Block:

A classe Block representa um bloco em uma blockchain.
Cada bloco possui os seguintes atributos:

timestamp: A data/hora em que o bloco foi criado.

data: Os dados associados a esse 

bloco (por exemplo, transações).

hash: O hash do bloco, calculado com base no hash do bloco anterior, 

timestamp e dados.
prevHash: O hash do bloco anterior na cadeia.

Método getHash():
O método getHash() calcula o hash do bloco atual.

Ele concatena o hash do bloco anterior, o timestamp e os dados em uma string e, em seguida, 

calcula o hash SHA-256 dessa string.
Exemplo de uso:

O código cria um bloco chamado genesisBlock com uma data de “2024-07-29” e uma única transação (“Primeira transação”).
O hash desse bloco é calculado e exibido no console.