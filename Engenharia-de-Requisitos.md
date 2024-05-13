> # Welcome to the Engenharia de Requisitos Session!

# 1 - Engenharia de Requisitos 

As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação. Ademais, a máquina possui um saldo do valor de dinheiro inserido por um cliente específico, as operações de compra de bilhetes debitarão do saldo da interação desse cliente, esse saldo é zerado quando o cliente retira o seu troco. O valor da operação é somado a quantia total de dinheiro coletado ao longo de suas várias operações.

# 1.1 - Catálogo dos Atores 

Ator | Descrição
-- | --
Cliente | Usuário da máquina de vender bilhetes.

# 1.2 - Diagrama dos Casos de Uso 
![image](https://github.com/luca-moraes/testesSoftwareAtividade6/blob/master/documentos/imagens/usecases.png?raw=true)


# 1.3 - Especificação dos Casos de Uso  

# 1.3.1 CSU01 – Inserir dinheiro
Identificador | CSU01
-- | --
Nome | Inserir dinheiro
Atores | Cliente
Sumário | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que a máquina deve aceitar mais de uma nota papel-moeda, fazendo com que a ação seja repetida quantas vezes for necessário para atingir o valor desejado pelo usuário para comprar suas passagens.
Complexidade | Médio
Regras de Negócio | N/D
Pré-condições | N/D
Pós-condição | O valor inserido é adicionado ao saldo total disponível.
Pontos de Inclusão | N/D
Pontos de Extensão | N/D

<table>
    <tr>
        <th colspan="2"><b>Fluxo Principal</b></th>
    </tr>
    <tr>
        <td><b>Ações do Ator</b></td>
        <td><b>Ações do Sistema</b></td>
    </tr>
    <tr>
        <td>1. O Cliente insere uma nota de papelmoeda.</td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td>
    </tr>
    <tr>
        <td></td>
        <td>3. O Sistema valida a nota de papel-moeda inserida.</td>
    </tr>
    <tr>
        <td></td>
        <td>4. O Sistema informa que a nota de papel-moeda foi aceita.</td>
    </tr>
    <tr>
        <td></td>
        <td>5. O Sistema adiciona o valor ao saldo disponível.</td>
    </tr>
    <tr>
        <td></td>
        <td>6. O sistema informa o saldo atual do cliente que está fazendo uso da máquina. Caso de Uso é encerrado.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2"><b>Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.</b></th>
    </tr>
    <tr>
        <td><b>Ações do Ator</b></td>
        <td><b>Ações do Sistema</b></td>
    </tr>
    <tr>
        <td></td>
        <td>1 O Sistema devolve a nota de papelmoeda.</td>
    </tr>
    <tr>
         <td></td>
         <td>2. Enquanto o Cliente não   retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</td>
    </tr>
    <tr>
        <td>3. O Cliente retira a nota de papel-moeda.</td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>4. Volta ao passo 6 do Fluxo Principal.</td>
    </tr>
</table>


# 1.3.2 CSU02 – Solicitar bilhete

Identificador | CSU02
-- | --
Nome | Solicitar bilhete
Atores | Cliente
Sumário | Um único bilhete de transporte é impresso.
Complexidade | Fácil
Regras de Negócio | N/D
Pré-condições | N/D
Pós-condição | Um bilhete é impresso e seu valor é debitado do saldo de valores disponíveis das notas que foram inseridas pelo Cliente.
Pontos de Inclusão | N/D
Pontos de Extensão | N/D

<table>
    <tr>
        <th colspan="2"><b>Fluxo Principal</b></th>
    </tr>
    <tr>
        <td><b>Ações do Ator</b></td>
        <td><b>Ações do Sistema</b></td>
    </tr>
    <tr>
        <td>1. O Cliente solicita impressão do bilhete de transporte.</td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>2. O Sistema verifica se o saldo é suficiente para a emissão do bilhete.</td>
    </tr>
    <tr>
        <td></td>
        <td>3. O Sistema debita o valor do bilhete do saldo disponível com as notas que o cliente inseriu na máquina.</td>
    </tr>
    <tr>
        <td></td>
        <td>4. O sistema informa o novo saldo atual. Caso de Uso é encerrado.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2"><b>Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</b></th>
    </tr>
    <tr>
        <td><b>Ações do Ator</b></td>
        <td><b>Ações do Sistema</b></td>
    </tr>
    <tr>
        <td></td>
        <td>1. O Sistema informa que o saldo é insuficiente.</td>
    </tr>
    <tr>
         <td></td>
         <td>2. Volta ao passo 3 do Fluxo Principal.</td>
    </tr>
</table>


# 1.3.2 CSU03 – Solicitar troco

Identificador | CSU03
-- | --
Nome | Solicitar troco
Atores | Cliente
Sumário | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.
Complexidade | Fácil
Regras de Negócio | N/D
Pré-condições | N/D
Pós-condição | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.
Pontos de Inclusão | N/D
Pontos de Extensão | N/D

<table>
    <tr>
        <th colspan="2"><b>Fluxo Principal</b></th>
    </tr>
    <tr>
        <td><b>Ações do Ator</b></td>
        <td><b>Ações do Sistema</b></td>
    </tr>
    <tr>
        <td>1. O Cliente solicita devolução do saldo restante como troco.</td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papelmoeda.</td>
    </tr>
    <tr>
        <td></td>
        <td>3. O Sistema zera o valor do saldo.</td>
    </tr>
    <tr>
        <td></td>
        <td>4. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="2"><b>Fluxo de Exceção 1: O saldo é insuficiente para emissão do bilhete.</b></th>
    </tr>
    <tr>
        <td><b>Ações do Ator</b></td>
        <td><b>Ações do Sistema</b></td>
    </tr>
    <tr>
        <td>1. O Cliente solicita devolução do saldo restante como troco.</td>
        <td></td>
    </tr>
    <tr>
         <td></td>
         <td>2. O Sistema fala que não tem saldo suficiente para solicitação de troco.</td>
    </tr>
</table>


# 1.4 Protótipos
# 1.4.1 Tela principal
![image](https://github.com/luca-moraes/testesSoftwareAtividade6/blob/master/documentos/imagens/tela1.png?raw=true)