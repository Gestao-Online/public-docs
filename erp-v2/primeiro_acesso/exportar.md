# 📤 Exportar

A opção **`Exportar`** está à disposição caso deseje realizar uma análise detalhada ou configurar o que será exportado. É possível personalizar completamente os campos e informações geradas. Em outras palavras, é um gerador de relatórios totalmente adaptável às necessidades! 😉👍

O ícone de acesso está logo ao lado do botão de configurar a grid:

{% hint style="warning" %}
**Filtros:** Para mais informações sobre como utilizar os filtros, [**`clique aqui`**](/erp-v2/primeiro_acesso/filtros.md) para acessar a explicação sobre cada parte desta função.
{% endhint %}

![](/erp-v2/assets/exportar_aba_vendas.png)

Ao clicar nele, uma janela pop-up será aberta com algumas funções pré-programadas para utilizar.

Com a janela aberta, selecione um dos modelos sugeridos, entre resumido ou detalhado, e veja os favoritos, tanto resumido quanto detalhado (no momento, eles estão vazios, mas criaremos um no decorrer da explicação):

{% hint style="info" %}
**Atenção:** Os filtros aplicados na tela irão interferir diretamente no resultado gerado pelos relatórios exportados! 😉👍
{% endhint %}

![](/erp-v2/assets/exportar_aba_vendas_janela.png)

## Botão começar exportação (Padrão) 

O primeiro botão é **`Começar exportação (Padrão)`**, conheceremos um pouco mais sobre ele:

![](/erp-v2/assets/exportar_aba_vendas_janela.gif)

Na tela de configuração, escolha a **forma de exportação dos dados**, entre *detalhado* ou *resumido*. Nas duas formas, é possível exportar em **Planilha** ou **PDF**. A escolha da orientação do PDF, entre *retrato* e *paisagem*, está disponível somente no resumido.

![](/erp-v2/assets/exportar_aba_vendas_plan_pdf.gif)

## Modo configuração padrão

Na escolha de um dos itens, há duas opções. No modo *Configuração padrão*, há os cards de preencher com todos os campos dentro. Enquanto isso, no modo de *Configuração e visualização*, há uma tela com a pré-visualização da estrutura do relatório.

No modo `Configuração padrão`, os campos dentro podem ser arrastados para mudar a posição, editar, excluir ou arrastar/selecionar novos campos no menu do lado esquerdo, para aparecer na exportação:

![](/erp-v2/assets/exportar_aba_config_padrao.gif)

Se por exemplo eu quiser selecionar os campos de um **Cliente/Parceiro**, ou um **Parceiro indicador**, e trazer seu nome, telefone ou e-mail, posso utilizar esta funcionalidade. Conseguindo assim uma visibilidade melhor das informações mostradas no arquivo **PDF** ou **Planilha** que você for exportar.

![](/erp-v2/assets/exportar_aba_config_padrao_campo_cliente.gif)

**Como você pode ver, são muitas opções para personalizar a exportação! 😁**

Além da opção de `Campos para exportação` que foi demonstrado acima, você tem a de `Agrupar coluna`, com ela, você pode separar os resultados exibidos com agrupamentos.

Veja o exemplo de uma planilha sem o agrupamento por coluna e com o agrupamento por coluna:

{% hint style="info" %}
**Informação:** No `Agrupar coluna` é permitido a seleção somente de uma coluna, e ela precisa ser adicionada no `Campos para exportação` antes disso!  😉👍
{% endhint %}

![Sem agrupamento por coluna](/erp-v2/assets/exportar_aba_plan_padrao.png)
![Com agrupamento por coluna](/erp-v2/assets/exportar_aba_plan_agrupar.png)

Por último, na opção de cálculos, você pode arrastar campos permitidos e fazer cálculos como somar quantidades ou valores de colunas permitidas.

![](/erp-v2/assets/exportar_aba_plan_calc.png)

![](/erp-v2/assets/exportar_aba_plan_calc.gif)

Colocando assim uma linha com o resultado desse cálculo para você. Observe o resultado em uma planilha exportada de exemplo:

![](/erp-v2/assets/exportar_aba_plan_calculo.png)

Também é possível utilizar o painel `Ordenação` para definir a sequência dos registros, em ordem crescente ou decrescente. Ao ordenar por mais de uma coluna, a ordem da lista define a prioridade:

![Ordenação das colunas na exportação](/erp-v2/assets/exportar_aba_ordenacao.png)

Para finalizar, em **Ocultar cabeçalho?**, selecione **Sim** para remover o cabeçalho personalizado ou **Não** para exibi-lo e, então, exporte o arquivo.

{% hint style="info" %}
**Informação:** O cabeçalho personalizado trará a logo de sua empresa e os dados de quem emitiu o item exportado, assim como a data e hora da emissão!  😉👍
{% endhint %}

![](/erp-v2/assets/exportar_aba_calc_exportar.gif)

## Modo configuração e visualização

Ao ativar o **`Modo de configuração de visualização`**, uma tela interativa é aberta, permitindo mover as colunas usando o mouse. As configurações de cálculo aparecem na parte inferior, e a ordenação é definida pelo ícone de cada coluna. A prévia mostra somente a estrutura, sem os dados reais.

Observe a demonstração que fizemos logo abaixo:

![](/erp-v2/assets/exportar_aba_modo_visual.gif)

## Recursos adicionais

Além das configurações anteriores, estão disponíveis os recursos abaixo, nos dois modos de configuração:

### Colunas calculadas

Permite criar novas colunas com fórmulas, condições, totais ou acumuladores, sem alterar os dados originais:

![Colunas calculadas na exportação](/erp-v2/assets/assets_relatorios_exportados_formatados_19.png)

### Formatação condicional

Permite destacar células ou linhas com cores quando uma condição for atendida:

![Formatação condicional na exportação](/erp-v2/assets/assets_relatorios_exportados_formatados_20.png)

### Tema do relatório

Ao desativar a opção **Usar tema padrão**, é possível personalizar as cores do relatório:

![Tema do relatório na exportação](/erp-v2/assets/assets_relatorios_exportados_formatados_21.png)

{% hint style="info" %}
**Informação:** Para ver o passo a passo e as regras de cada recurso, [**`clique aqui`**](/erp-v2/primeiro_acesso/relatorio_exportados_formatados.md) para acessar a documentação de **Relatórios Exportados/Formatados**.
{% endhint %}

## Salvando favoritos

Finalizando o modo de exportação, saiba que esse modelo que criamos você pode salvar nos favoritos, e salvar quantos favoritos precisar, para utilizar sempre que quiser! 😁

O favorito também guarda a ordenação, as colunas calculadas, as regras de formatação condicional e o tema do relatório.

Clicando no botão **`Adicionar aos favoritos ⭐`** o modelo ficará disponível na janela que vimos no início da explicação. Observe abaixo o exemplo de uso:

![](/erp-v2/assets/exportar_aba_salvar_fav.gif)

Observe que ao salvar um modelo de exportação, uma nova opção surge com o nome que você digitou e o botão de editar o nome do favorito fica disponível para você:

![](/erp-v2/assets/exportar_edit_nome.png)

Na tela de início da exportação, temos os favoritos detalhados e resumidos. 

No exemplo deixamos um item salvo, ele tem três botões de ação:

- <img src="/erp-v2/assets/icon_ver_item.png" alt="" data-size="line"> Ver Item;
- <img src="/erp-v2/assets/icon_editar_item.png" alt="" data-size="line"> Editar Item;
- <img src="/erp-v2/assets/icon_excluir.png" alt="" data-size="line"> Excluir.

![](/erp-v2/assets/exportar_favoritos.png)

Quando você clicar para ver um item favorito, o formato de visualização será mais curto e objetivo.

Mas sempre que precisar, você pode editar o modelo que salvou clicando no botão **`Editar modelo`**

![](/erp-v2/assets/exportar_favoritos_editar.png)

## Modelos sugeridos

Os modelos sugeridos são oferecidos conforme a tela que você estiver tentando exportar as informações, com campos já pré-selecionados com base no que você possivelmente precisará ver no relatório que será gerado. 

Lembrando que os modelos mostrados abaixo são um exemplo, cada tela poderá ter opções diferentes:

![](/erp-v2/assets/exportar_aba_modelo_sugestao.png)

Mesmo esses modelos estando prontos para você exportar, as modificações podem ser feitas a qualquer momento, arrastando novos campos ou removendo campos de que não precisará, e você pode salvar essas modificações como favoritos:

![](/erp-v2/assets/exportar_aba_editar_modelo.gif)