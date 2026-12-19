# Exercício de Fixação: Conta Bancária

Programa em **Java** que simula o cadastro de uma conta bancária, com depósito inicial opcional, depósitos e saques (com taxa).

## Sobre o exercício

Para abrir uma conta, é necessário informar:

- o **número da conta**
- o **nome do titular**
- o **depósito inicial** (opcional)

### Regras de negócio

- O **número da conta nunca pode ser alterado** depois que a conta é aberta.
- O **nome do titular pode ser alterado** (por exemplo, por casamento).
- O **saldo não pode ser alterado livremente**: só aumenta por meio de **depósitos** e só diminui por meio de **saques**.
- Cada **saque** tem uma **taxa de $ 5.00**.
- A conta **pode ficar com saldo negativo** se o saldo não for suficiente para o saque e/ou a taxa.
- Se não houver depósito inicial, o saldo começa em **zero**.

### O que o programa faz

1. Cadastra uma conta, perguntando se há depósito inicial.
2. Realiza um depósito.
3. Realiza um saque.
4. Mostra os dados da conta após cada operação.

## Conceitos praticados

- Classes e objetos
- Encapsulamento (atributos privados, getters e setters)
- Construtores e sobrecarga de construtores
- Métodos com regras de negócio (`deposit`, `withdraw`)
- Entrada e saída de dados com `Scanner`

## Como executar

### Pelo IntelliJ IDEA

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/exercicio-conta-bancaria.git
   ```
2. Abra a pasta no IntelliJ (**File → Open**).
3. Abra a classe principal (`Program`) e clique em **Run**.

### Pelo terminal

Dentro da pasta `src` do projeto:

```bash
javac application/Program.java
java application.Program
```

> Ajuste os nomes de pacote e arquivo conforme a estrutura do seu projeto.

## Exemplos para testar

### Exemplo 1: com depósito inicial

| Entrada | Valor |
|---|---|
| Número da conta | `8532` |
| Titular | `Alex Green` |
| Depósito inicial? | `y` |
| Valor do depósito inicial | `500.00` |
| Depósito | `200.00` |
| Saque | `300.00` |

Saída esperada:

```
Enter account number: 8532
Enter account holder: Alex Green
Is there an initial deposit (y/n)? y
Enter initial deposit value: 500.00

Account data:
Account 8532, Holder: Alex Green, Balance: $ 500.00

Enter a deposit value: 200.00
Updated account data:
Account 8532, Holder: Alex Green, Balance: $ 700.00

Enter a withdraw value: 300.00
Updated account data:
Account 8532, Holder: Alex Green, Balance: $ 395.00
```

Cálculo do saldo final: 500 + 200 − 300 − 5 (taxa) = **395.00**.

### Exemplo 2: sem depósito inicial

| Entrada | Valor |
|---|---|
| Número da conta | `1101` |
| Titular | `Maria Silva` |
| Depósito inicial? | `n` |
| Depósito | `100.00` |
| Saque | `50.00` |

Saldo após cada operação: `0.00` → `100.00` → `45.00` (100 − 50 − 5).

### Exemplo 3: saldo negativo

| Entrada | Valor |
|---|---|
| Número da conta | `2020` |
| Titular | `João Souza` |
| Depósito inicial? | `n` |
| Depósito | `10.00` |
| Saque | `30.00` |

Saldo após cada operação: `0.00` → `10.00` → `-25.00` (10 − 30 − 5).

## Autor

Feito por **Diogo** como exercício do curso de Java.

- GitHub: DiogoManciniDev https://github.com/diogomancini2007-wq
- LinkedIn: Diogo Barros Mancini https://www.linkedin.com/in/diogo-barros-mancini-0838b0300/