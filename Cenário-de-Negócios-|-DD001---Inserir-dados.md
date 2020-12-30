## Descrição
Usuário insere os dados necessários para fazer a conta.

## Atividades de negócio
* Usuário
  * Insere os dados

* Sistema
  * Faz a verificação das entradas
  * Mostra erro
  * Faz o cálculo
  * Mostra o resultado

## Diagrama
![Diagrama - Inserir Dados](https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/blob/master/arquivos/_documentacao/_cenario-de-negocio/Inserir-dados/Inserir-dados.png)

## Fluxos
### Fluxo Principal
<table>
    <tr>
        <th colspan="2">Fluxo Principal</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="3">1. Usuário insere os dados</td>
        <td>2. Sistema verifica os dados</td>
    </tr>
    <tr>
        <td>3. Sistema faz o cálculo</td>
    </tr>
    <tr>
        <td>4. Sistema exibe o resultado</td>
    </tr>
</table>

***
### Fluxos Alternativos
<table>
    <tr>
        <th colspan="2">01 Fluxo alternativo - Entrada inválida</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="2"></td>
        <td>3. Sistema detecta erro de entrada de dado</td>
    </tr>
    <tr>
        <td>4. Sistema exibe a mensagem de erro</td>
    </tr>
</table>

***
### Resumo

<table>
    <tr>
        <td><b>Identificador</b></td>
        <td>DD001</td>
    </tr>
    <tr>
        <td><b>Nome</b></td>
        <td>Inserir dados</td>
    </tr>
    <tr>
        <td><b>Atores</b></td>
        <td>Usuário</td>
    </tr>
    <tr>
        <td><b>Sumário</b></td>
        <td>Usuário coloca os dados para a conta</td>
    </tr>
    <tr>
        <td><b>Complexidade</b></td>
        <td>Fácil</td>
    </tr>
    <tr>
        <td><b>Pré-condições</b></td>
        <td>Não há</td>
    </tr>
    <tr>
        <td><b>Pós-condição</b></td>
        <td>Sistema mostra resultado ou erro</td>
    </tr>
    <tr>
        <td><b>Pontos de Inclusão</b></td>
        <td>Não há</td>
    </tr>
    <tr>
        <td><b>Pontos de Extensão</b></td>
        <td>Não há</td>
    </tr>
</table>

