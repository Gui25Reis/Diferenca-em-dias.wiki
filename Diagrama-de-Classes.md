# GUIA

<table align="center" style="margin: 0px auto;">
    <tr>
        <th colspan="2">GUIA</th>
    </tr>
    <tr>
        <th colspan="2"><a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#diagrama">1. Diagrama</a></th>
    </tr>
    <tr>
        <td><b>Diagrama</b></td>
        <td>Relacionamento entra cada uma das classes.</td>
    </tr>
    <tr>
        <th colspan="2"><a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#dicion%C3%A1rio">2. Dicionário</a></th>
    </tr>
    <tr>
        <th>Classe</th>
        <th>Objetivo</th>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-dif_emdias">Dif_emDias</a></td>
        <td>Fazer o cálculo de dias entre duas datas. </td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-language">Language</a></td>
        <td>Definir o texto e o idioma mostrado. </td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_home">Gui_home</a></td>
        <td>Cria a área principal da Interface. </td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_config">Gui_config</a></td>
        <td>Cria a página de configuração da Interface. </td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_popup">Gui_popup</a></td>
        <td>Criar o PopUp de aviso. </td>
    </tr>
    <tr>
        <td> <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_main">Gui_main</a></td>
        <td>Criação da janela principal e também onde junta as outras janelas. </td>
    </tr>
</table>


# Diagrama
![Diagrama de classes](https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/blob/master/arquivos/_documentacao/_diagrama-de-classes/Diagrama%20de%20Clases%20-%20Diferen%C3%A7a%20em%20dias%2002.jpg)

# Dicionário
## Classe Dif_emDias
**Objetivo:** Fazer o cálculo de dias entre duas datas.

<table>
    <tr>
        <th colspan="3">Entidade: Dif_emDias</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="7">Atributos</td>
        <td>mes</td>
        <td>Guarda a quantidade de dias de cada mês.</td>
    </tr>
    <tr>
        <td>dia_Ini</td>
        <td>Dia inicial.</td>
    </tr>
    <tr>
        <td>mes_Ini</td>
        <td>Mês inicial.</td>
    </tr>
    <tr>
        <td>ano_Ini</td>
        <td>Ano inicial.</td>
    </tr>
    <tr>
        <td>dia_Fin</td>
        <td>Dia final.</td>
    </tr>
    <tr>
        <td>mes_Fin</td>
        <td>Mês final.</td>
    </tr>
    <tr>
        <td>ano_Fin</td>
        <td>Ano final.</td>
    </tr>
    <tr>
        <td rowspan="5">Métodos</td>
        <td>dif_dias()</td>
        <td>Pega a diferença de dias entre um intervalo de meses.</td>
    </tr>
    <tr>
        <td>bissexto()</td>
        <td>Faz o cálculo da quantidade de anos bissextos entre o intervalo das datas.</td>
    </tr>
    <tr>
        <td>setDatas()</td>
        <td>Define a data inicial e final.</td>
    </tr>
    <tr>
        <td>is_possible()</td>
        <td>Verifica se é possível fazer a conta.</td>
    </tr>
    <tr>
        <td>result()</td>
        <td>Cria o resultado.</td>
    </tr>
</table>


## Classe Language
**Objetivo:** Definir o texto e o idioma mostrado.

<table>
    <tr>
        <th colspan="3">Entidade: Language</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="1">Atributos</td>
        <td>list</td>
        <td>Guarda as frases que serão usadas.</td>
    </tr>
    <tr>
        <td rowspan="3">Métodos</td>
        <td>pt_br()</td>
        <td>Frases em Português-Brasil.</td>
    </tr>
    <tr>
        <td>eng()</td>
        <td>Frases em Inglês.</td>
    </tr>
    <tr>
        <td>getList()</td>
        <td>Retorna a lista com o conjunto de frases.</td>
    </tr>
</table>


## Classe Gui_home
Classe filha de [QtWidgets.QWidget](https://doc.qt.io/qt-5/qwidget.html) da biblioteca de interface gráfica ([PyQt5](https://pypi.org/project/PyQt5/)).

**Objetivo:** Cria a área principal da Interface.


<table>
    <tr>
        <th colspan="3">Entidade: Gui_home</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="10">Atributos</td>
        <td>lg</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-language">Language</a>.</td>
    </tr>
    <tr>
        <td>txts</td>
        <td>Lista com os textos que serão usados.</td>
    </tr>
    <tr>
        <td>res</td>
        <td>Guarda as respostas.</td>
    </tr>
    <tr>
        <td>calculo</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-dif_emDias">Dif_emDias</a>.</td>
    </tr>
    <tr>
        <td>lb_Inicial</td>
        <td>Local onde mostra o texto da data inicial.</td>
    </tr>
    <tr>
        <td>dta_Inicial</td>
        <td>Entrada da data inicial.</td>
    </tr>
    <tr>
        <td>lb_Final</td>
        <td>Local onde mostra o texto da data final.</td>
    </tr>
    <tr>
        <td>dta_Final</td>
        <td>Entrada da data final.</td>
    </tr>
    <tr>
        <td>lb_Resposta</td>
        <td>Local onde mostra o resultado.</td>
    </tr>
    <tr>
        <td>bt_Ok</td>
        <td>Botão para confirmar a conta.</td>
    </tr>
    <tr>
        <td rowspan="11">Métodos</td>
        <td>gui_Ui()</td>
        <td>Coloca os elementos na interface.</td>
    </tr>
    <tr>
        <td>lbl()</td>
        <td>Cria as áreas de texto (<i>labels</i>).</td>
    </tr>
    <tr>
        <td>dta()</td>
        <td>Cria as entradas.</td>
    </tr>
    <tr>
        <td>fix_Date()</td>
        <td>Deixa a data no padrão dd/MM/aaaa.</td>
    </tr>
    <tr>
        <td>format_Date()</td>
        <td>Deixa a data com a configuração definida.</td>
    </tr>
    <tr>
        <td>fix_bkColor()</td>
        <td>Muda a cor de fundo das entradas.</td>
    </tr>
    <tr>
        <td>translate()</td>
        <td>Define os textos.</td>
    </tr>
    <tr>
        <td>ok_Action()</td>
        <td>Ação do botão "ok".</td>
    </tr>
    <tr>
        <td>setDateFormat()</td>
        <td>Define o formato das datas.</td>
    </tr>
    <tr>
        <td>clearResult()</td>
        <td>Limpa a área onde mostra o resultado.</td>
    </tr>
    <tr>
        <td>setLanguage()</td>
        <td>Define o idioma da página.</td>
    </tr>
</table>


## Classe Gui_config
Classe filha de [QtWidgets.QWidget](https://doc.qt.io/qt-5/qwidget.html) da biblioteca de interface gráfica ([PyQt5](https://pypi.org/project/PyQt5/)).

**Objetivo:** Cria a página de configuração da Interface.

<table>
    <tr>
        <th colspan="3">Entidade: Gui_config</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="11">Atributos</td>
        <td>lg</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-language">Language</a>.</td>
    </tr>
    <tr>
        <td>txts</td>
        <td>Lista com os textos que serão usados.</td>
    </tr>
    <tr>
        <td>gBox_Config</td>
        <td>Área de todas as configurações.</td>
    </tr>
    <tr>
        <td>gBox_Lang</td>
        <td>Área de configuração do idioma.</td>
    </tr>
    <tr>
        <td>rbt_PtBr</td>
        <td>Botão do idioma Português-Brasil.</td>
    </tr>
    <tr>
        <td>rbt_PtBr</td>
        <td>Botão do idioma English.</td>
    </tr>
    <tr>
        <td>gBox_Geral</td>
        <td>Área de configuração do formato da data.</td>
    </tr>
    <tr>
        <td>lbl_Format</td>
        <td>Local onde mostra o texto de formatação da data.</td>
    </tr>
    <tr>
        <td>cBox_Datas</td>
        <td>Botão das opções dos formatos das datas.</td>
    </tr>
    <tr>
        <td>bt_Salvar</td>
        <td>Botão para salvar as mudanças.</td>
    </tr>
    <tr>
        <td>bt_Sair</td>
        <td>Botão para sair da área de configuração.</td>
    </tr>
    <tr>
        <td rowspan="9">Métodos</td>
        <td>gui_Ui()</td>
        <td>Coloca os elementos na interface.</td>
    </tr>
    <tr>
        <td>gBox()</td>
        <td>Cria os grupos das áreas de configuração.</td>
    </tr>
    <tr>
        <td>bts()</td>
        <td>Cria os botões.</td>
    </tr>
    <tr>
        <td>opc_Language()</td>
        <td>Verifica qual opção foi escolhida do idioma.</td>
    </tr>
    <tr>
        <td>translate()</td>
        <td>Define os textos.</td>
    </tr>
    <tr>
        <td>getPadrao()</td>
        <td>Mostra as opções escolhidas no momento.</td>
    </tr>
    <tr>
        <td>setPadrao()</td>
        <td>Define as opções.</td>
    </tr>
    <tr>
        <td>setBotoes()</td>
        <td>Define os botões que serão marcados.</td>
    </tr>
    <tr>
        <td>setLanguage()</td>
        <td>Define o idioma da página.</td>
    </tr>
</table>


## Classe Gui_popup
Classe filha de [QMessageBox](https://doc.qt.io/qt-5/qmessagebox.html) da biblioteca de interface gráfica ([PyQt5](https://pypi.org/project/PyQt5/)).

**Objetivo:** Criar PopUp de aviso.

<table>
    <tr>
        <th colspan="3">Entidade: Gui_popup</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="4">Atributos</td>
        <td>lg</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-language">Language</a>.</td>
    </tr>
    <tr>
        <td>txts</td>
        <td>Lista com os textos que serão usados.</td>
    </tr>
    <tr>
        <td>bt_Sair</td>
        <td>Botão "sair".</td>
    </tr>
    <tr>
        <td>bt_Salvar</td>
        <td>Botão "salvar".</td>
    </tr>
    <tr>
        <td rowspan="5">Métodos</td>
        <td>gui_Ui()</td>
        <td>Coloca os elementos na interface.</td>    
    </tr>
    <tr>
        <td>translate()</td>
        <td>Define os textos.</td>
    </tr>
    <tr>
        <td>show_PopUp()</td>
        <td>Mostra o Pop-Up.</td>
    </tr>
    <tr>
        <td>getSave()</td>
        <td>Retorna o botão "salvar".</td>
    </tr>
    <tr>
        <td>setLanguage()</td>
        <td>Define o idioma da página.</td>
    </tr>
</table>


## Classe Gui_main
Classe filha de [QtWidgets.QMainWindow](https://doc.qt.io/qt-5/qmainwindow.html) da biblioteca de interface gráfica ([PyQt5](https://pypi.org/project/PyQt5/)).

**Objetivo:** Criação da janela principal e também onde junta as outras janelas.

<table>
    <tr>
        <th colspan="3">Entidade: Gui_main</th>
    </tr>
    <tr>
        <th></th>
        <th>Nome</th>
        <th>Definição</th>
    </tr>
    <tr>
        <td rowspan="12">Atributos</td>
        <td>home</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_home">Gui_home</a>.</td>
    </tr>
    <tr>
        <td>config</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_config">Gui_config</a>.</td>
    </tr>
    <tr>
        <td>popup</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-gui_popup">Gui_popup</a>.</td>
    </tr>
    <tr>
        <td>lg</td>
        <td>Objeto instanciado da classe <a href="https://github.com/Gui25Reis/DIferenca-de-datas-em-dias/wiki/Diagrama-de-Classes#classe-language">Language</a>.</td>
    </tr>
    <tr>
        <td>txts</td>
        <td>Lista com os textos que serão usados.</td>
    </tr>
    <tr>
        <td>root</td>
        <td>Área central para os <i>widgets</i>.</td>
    </tr>
    <tr>
        <td>menubar</td>
        <td>Área do menu superior da janela.</td>
    </tr>
    <tr>
        <td>allPages</td>
        <td>Área onde as outras janelas serão colocadas.</td>
    </tr>
    <tr>
        <td>mnConfig</td>
        <td>Opção "configuração" do menu.</td>
    </tr>
    <tr>
        <td>actPref</td>
        <td>Botão "preferência".</td>
    </tr>
    <tr>
        <td>mnEditar</td>
        <td>Opção "editar" do menu.</td>
    </tr>
    <tr>
        <td>actLimpar</td>
        <td>Botão "limpar tudo".</td>
    </tr>
    <tr>
        <td rowspan="8">Métodos</td>
        <td>gui_Ui()</td>
        <td>Coloca os elementos na interface.</td>    
    </tr>
    <tr>
        <td>changeWid()</td>
        <td>Muda entre as janelas.</td>
    </tr>
    <tr>
        <td>pref_Action()</td>
        <td>Ação do botão "preferência".</td>
    </tr>
    <tr>
        <td>salvar_Action()</td>
        <td>Ação dos botões "salvar".</td>
    </tr>
    <tr>
        <td>sair_Action()</td>
        <td>Ação dos botões "sair".</td>
    </tr>
    <tr>
        <td>setNovo()</td>
        <td>Define as novas configurações.</td>
    </tr>
    <tr>
        <td>setLanguage()</td>
        <td>Define o idioma da página.</td>
    </tr>
    <tr>
        <td>translate()</td>
        <td>Define os textos.</td>
    </tr>
</table>
