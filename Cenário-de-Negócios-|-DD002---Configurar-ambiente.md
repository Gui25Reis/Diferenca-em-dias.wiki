## Diagrama
![diagrama cenário de Negócio](https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/blob/master/arquivos/_documentacao/_cenario-de-negocio/Configurar-ambiente/Configurar-ambiente-02-OK.png)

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
        <td>01. Usuário configura o ambiente</td>
        <td></td>
    </tr>
    <tr>
        <td rowspan="2">02. Salva as alterações</td>
        <td>03. Sistema faz a configuração</td>
    </tr>
    <tr>
        <td>04. Volta pra área inicial</td>
    </tr></table>

***

### Fluxos Alternativos
#### 01 Fluxo Alternativo - Sair sem ter feito nenhuma alteração.
<table>
    <tr>
        <th colspan="2">01 Fluxo Alternativo - Passo 02</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="4">02. Sair sem salvar as alterações</td>
    </tr>
    <tr>
        <td>03. Sistema verifica se houve mudança</td>
    </tr>
    <tr>
        <td>04. Sistema mantém as configurações que estavam</td>
    </tr>
    <tr>
        <td>05. Volta pra área inicial</td>
    </tr>
</table>

#### .

#### 02 Fluxo Alternativo - Sair com mudanças feitas e não salvar elas.
<table>
    <tr>
        <th colspan="2">02 Fluxo Alternativo - Passo 02</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="3">02. Sair sem salvar as alterações</td>
    </tr>
    <tr>
        <td>03. Sistema verifica se houve mudança</td>
    </tr>
    <tr>
        <td>04. Sistema pergunta se desejar salvar as alterações feitas</td>
    </tr>
    <tr>
        <td rowspan="3">05. Sair sem salvar as alterações</td>
    </tr>
    <tr>
        <td>06. Sistema mantém as configurações que estavam</td>
    </tr>
    <tr>
        <td>07. Volta pra área inicial</td>
    </tr>
</table>

#### .

#### 03 Fluxo Alternativo - Sair com mudanças feitas e salvar elas.
<table>
    <tr>
        <th colspan="2">03 Fluxo Alternativo - Passo 02</th>
    </tr>
    <tr>
        <th>Ações do Ator</th>
        <th>Ações do Sistema</th>
    </tr>
    <tr>
        <td rowspan="3">02. Sair sem salvar as alterações</td>
    </tr>
    <tr>
        <td>03. Sistema verifica se houve mudança</td>
    </tr>
    <tr>
        <td>04. Sistema pergunta se desejar salvar as alterações feitas</td>
    </tr>
    <tr>
        <td rowspan="3">05. Salvar alterações e sair</td>
    </tr>
    <tr>
        <td>06. Sistema faz as configurações</td>
    </tr>
    <tr>
        <td>07. Volta pra área inicial</td>
    </tr>
</table>

## Resumo

<table>
    <tr>
        <td><b>Identificador</b></td>
        <td>MD002</td>
    </tr>
    <tr>
        <td><b>Nome</b></td>
        <td>Configurar ambiente</td>
    </tr>
    <tr>
        <td><b>Atores</b></td>
        <td>Usuário</td>
    </tr>
    <tr>
        <td><b>Sumário</b></td>
        <td>Usuário configura o ambiente</td>
    </tr>
    <tr>
        <td><b>Complexidade</b></td>
        <td>Média</td>
    </tr>
    <tr>
        <td><b>Pré-condições</b></td>
        <td>Programa já iniciado</td>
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
