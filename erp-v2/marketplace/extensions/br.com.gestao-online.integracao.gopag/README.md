<div style="text-align: justify">

## Integração GoPag — Pague com TAP

A extensão **Integração GoPag** permite receber as vendas presenciais do Gestão Online usando o **celular como maquininha**, com o **Tap to Pay da GoPag**. O cliente paga por aproximação (cartão, celular ou relógio) no aplicativo GoPag e o pagamento é vinculado automaticamente ao financeiro da venda, sem digitação manual.

Funciona com **cartão de crédito** e **cartão de débito**. No crédito, o parcelamento segue a quantidade de parcelas definida na negociação da venda.

⚠️ Para usar a extensão é necessário ter uma **conta GoPag** cadastrada em **Contas** no Gestão Online e o **aplicativo GoPag** instalado no celular que vai receber o pagamento.

# Configurar a extensão no Gestão Online

Acesse a extensão **Integração GoPag** no Marketplace e clique em **Configurações**. Será exibida a janela **Configurar Tap to Pay** com a opção:

- **Exige usuário logado:** quando marcada, o pagamento só pode ser feito com um usuário logado no aplicativo GoPag. Desmarcada, o QR Code permite iniciar o pagamento em uma sessão temporária.

Clique em **Salvar configuração**.

# Habilitar o Tap to Pay na conta GoPag

Acesse **Contas**, abra a conta da **GoPag** e, na aba **Geral**, ative a opção **Pagamento Cartão Físico (Tap to pay)**. Depois, salve a conta.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_01.png?raw=true" alt="Opção Pagamento Cartão Físico (Tap to pay) na conta GoPag" width="700">
</div>

# Botão Pague com TAP na venda

Com a opção ativada na conta, o botão **Pague com TAP** passa a aparecer na tela da **movimentação (venda)**.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_02.png?raw=true" alt="Botão Pague com TAP" width="80">
</div>

⚠️ O financeiro da venda precisa estar na conta GoPag, com forma de pagamento **cartão de crédito** ou **cartão de débito**.

# Iniciar o pagamento

Ao clicar em **Pague com TAP**, será aberta a janela **Pague com o Tap to Pay da GOpag**:

- **Clicando na imagem**, abre a página para **baixar e instalar o aplicativo GoPag** (App Store ou Google Play).
- **Clicando em "Veja como funciona, clique aqui"**, abre o tutorial mostrando como funciona o pagamento com Tap to Pay.

Para gerar a cobrança, clique em **Iniciar pagamento com celular**.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_03.png?raw=true" alt="Janela Pague com o Tap to Pay da GOpag" width="600">
</div>

⚠️ Antes de abrir a janela, o sistema valida a venda. Se houver algum problema na configuração (conta, banco ou forma de pagamento), será exibida a mensagem **Não foi possível preparar o pagamento TAP** com o motivo.

# QR Code de pagamento

Será exibido o **QR Code** da cobrança. Leia o QR Code com o celular que tem o aplicativo GoPag ou, se estiver no próprio celular, clique em **Abrir o mesmo link no aplicativo GoPag**. No aplicativo, o cliente aproxima o cartão, celular ou relógio para pagar.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_04.png?raw=true" alt="QR Code de pagamento Tap to Pay" width="500">
</div>

Enquanto a janela estiver aberta, o sistema **verifica o pagamento automaticamente a cada 3 segundos, por até 5 minutos**:

- **Já foi pago:** faz a verificação na hora, sem esperar a próxima consulta.
- **Fechar:** fecha a janela e para a verificação. A cobrança continua existindo na GoPag.
- Se a GoPag informar que o pagamento falhou, foi cancelado ou expirou, será exibida a mensagem **Pagamento não concluído** com o status retornado.
- Se os 5 minutos acabarem sem confirmação, será exibida a mensagem **Tempo de espera encerrado**.

⚠️ Se a janela for fechada ou o tempo acabar, **confira o status do pagamento antes de gerar outra cobrança**, para não cobrar o cliente duas vezes.

# Vinculando o pagamento à venda

Assim que a GoPag confirma o pagamento, será exibida a mensagem **Pagamento confirmado na GoPag — Aguardando para vincular o pagamento**.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_05.png?raw=true" alt="Aguardando para vincular o pagamento" width="600">
</div>

- **Cartão de crédito:** o sistema aguarda até **20 segundos**, consultando a venda a cada 3 segundos. Se nesse tempo o financeiro da venda já ficar **concluído**, o processo é finalizado. Caso contrário, ao final dos 20 segundos, o pagamento é vinculado ao financeiro pelo **código de autorização (AUTO)** da transação.
- **Cartão de débito:** o pagamento é vinculado na hora pelo **código de autorização (AUTO)**.

Durante esse processo, não feche nem atualize a página.

# Aviso de vínculo não concluído

Se o pagamento foi confirmado na GoPag, mas não foi possível vinculá-lo à venda, será exibido um aviso com o motivo. Por exemplo: **Já há uma transação em andamento**, quando o financeiro já possui uma transação sendo processada.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_06.png?raw=true" alt="Aviso de pagamento confirmado na GoPag" width="500">
</div>

⚠️ Nesse caso, **o cliente já pagou**. Não gere outra cobrança: confira o financeiro da venda antes de tentar novamente.

# Pagamento recebido

Com o pagamento vinculado, será exibida a mensagem **Pagamento recebido** e a venda é atualizada automaticamente com o financeiro baixado.

<div style="text-align: center">
    <img src="https://github.com/Gestao-Online/public-docs/blob/cdcf245f366873878aea3e14e6dd8a947e99e3a0/erp-v2/marketplace/extensions/br.com.gestao-online.integracao.gopag/assets/extensao_gopag_07.png?raw=true" alt="Pagamento recebido" width="500">
</div>

</div>
