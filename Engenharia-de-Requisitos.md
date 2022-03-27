As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

# Catálogo dos Atores

| Ator    | Descrição                              |
|:--------|----------------------------------------|
| Cliente | Usuário da máquina de vender bilhetes. |

# Diagrama os Casos de Uso

# Especificação dos Casos de Uso
![Use cases](./images/use-cases.png)

# Especificação dos Casos de Uso
## CSU01 - Inserir dinheiro


| Identificador      | CSU01                                                                                                                                                     |
|:-------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Nome               | Inserir dinheiro                                                                                                                                          |
| Atores             | Cliente                                                                                                                                                   |
| Sumário            | Uma quantia de dinheiro é inserida na máquina. <br> É importante ressaltar que essa quantia sempre <br> é representada por uma única nota de papel-moeda. |
| Complexidade       | Médio                                                                                                                                                     |
| Regras de negócio  | N/D                                                                                                                                                       |
| Pré-condições      | N/D                                                                                                                                                       |
| Pós-condição       | O valor inserido é adicionado ao saldo total <br> disponível.                                                                                             |
| Pontos de Inclusão | N/D                                                                                                                                                       |
| Pontos de Extensão | N/D                                                                                                                                                       |


**Fluxo Principal**
| Ações do Ator                                     | Ações do Sistema                                                                               |
|:--------------------------------------------------|:-----------------------------------------------------------------------------------------------|
| 1. O Cliente insere uma nota de papel- <br> moeda |                                                                                                |
|                                                   | 2. O Sistema mostra uma mensagem <br> informando para o Cliente aguardar <br> alguns instantes |
|                                                   | 3. O Sistema valida a nota de papel-moeda <br> inserida.                                       |
|                                                   | 4. O Sistema adiciona o valor ao saldo <br> disponível.                                        |
|                                                   | 5. O Sistema informa que a nota de papel- <br> moeda foi aceita.                               |
|                                                   | 6. O sistema informa o saldo atual. Caso <br> de Uso é encerrado.                              |

**Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.**
| Ações do Ator                              | Ações do Sistema                                                                                                           |
|:-------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------|
|                                            | 1. O Sistema devolve a nota de papel- <br> moeda                                                                           |
|                                            | 2. Enquanto o Cliente não retirar a nota de <br> papel-moeda, o Sistema informa que a <br> nota de papel-moeda é inválida. |
| 3. O Cliente retira a nota de papel-moeda. |                                                                                                                            |
|                                            | 4. Volta ao passo 6 do Fluxo Principal.                                                                                    |

## CSU02 - Solicitar bilhete

| Identificador      | CSU02                                                                  |
|:-------------------|:-----------------------------------------------------------------------|
| Nome               | Solicitar bilhete                                                      |
| Atores             | Cliente                                                                |
| Sumário            | Um ûnico bilhete de transporte é impresso                              |
| Complexidade       | Fácil                                                                  |
| Regras de negócio  | N/D                                                                    |
| Pré-condições      | N/D                                                                    |
| Pós-condição       | Um bilhete é impresso e seu valor é debitado do saldo <br> disponível. |
| Pontos de Inclusão | N/D                                                                    |
| Pontos de Extensão | N/D                                                                    |

**Fluxo Principal**
| Ações do Ator                                                  | Ações do Sistema                                                  |
|:---------------------------------------------------------------|:------------------------------------------------------------------|
| 1. O Cliente solicita impressão do bilhete <br> de transporte. |                                                                   |
|                                                                | 2. O Sistema verifica o saldo                                     | 
|                                                                | 3. O sistema debita o valor do saldo                              |
|                                                                | 4. O sistema emite o bilhete                                      | 
|                                                                | 5. O sistema informa o saldo atual. Caso <br> de Uso é encerrado. |

**Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.**
| Ações do Ator | Ações do Sistema                                      |
|:--------------|:------------------------------------------------------|
|               | 1. O Sistema informa que o saldo é <br> insuficiente. |
|               | 2. Volta ao passo 3 do Fluxo Principal.               |

## CSU03 - Solicitar troco

| Identificador      | CSU03                                                                                 |
|:-------------------|:--------------------------------------------------------------------------------------|
| Nome               | Solicitar troco                                                                       |
| Atores             | Cliente                                                                               |
| Sumário            | O troco é devolvido. Vale ressaltar que o troco também é em <br> nota de papel-moeda. |
| Complexidade       | Fácil                                                                                 |
| Regras de negócio  | N/D                                                                                   |
| Pré-condições      | N/D                                                                                   |
| Pós-condição       | O valor em nota de papel-moeda é devolvido e o saldo <br> disponível é zerado.        |
| Pontos de Inclusão | N/D                                                                                   |
| Pontos de Extensão | N/D                                                                                   |

**Fluxo Principal**
| Ações do Ator                                                      | Ações do Sistema                                                                                  |
|:-------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------|
| 1. O Cliente solicita devolução do saldo <br> restante como troco. |                                                                                                   |
|                                                                    | 2. O Sistema verifica o saldo e devolve a <br> quantidade do saldo em notas de papel- <br> moeda. |
|                                                                    | 3. O Sistema zera o valor do saldo.                                                               |
|                                                                    | 4. O sistema informa o saldo atual. Caso <br> de Uso é encerrado.                                 |

# Protótipos
## Tela principal

![Tela Principal](./images/tela_principal.png)

