Cenário de Uso: Assinar Plano de Refeições — Minha Refeição

Os dois diagramas correspondem ao cenário de uso do enunciado, ao protótipo de telas e ao diagrama de classes de domínio. As classes de domínio (Assinante, Assinatura, Plano, PreferenciaAlimentar, Cardapio, Prato, Pedido, ItemPedido, Endereco, Pagamento, CartaoDeCredito, OperadoraCartaoDeCredito) viram classes de projeto com métodos, e a elas se somam as classes de projeto novas (Controller, Collection, Processors, Proxy e Boundary).

Os blocos Mermaid podem ser colados direto em uma página da Wiki do GitHub, que os renderiza.

Por: Laura Yumi Rodrigues Shiguemori - RA: 10735619


***

1. Diagrama de Sequência

Cobre o fluxo principal (passos 1 a 32) e os fluxos alternativos FA1, FA2 e FA3 como fragmentos alt. Os passos 10 a 18 (pratos, acompanhamentos e sobremesas) repetem a mesma troca de mensagens e por isso aparecem como um loop sobre as três categorias.

sequenceDiagram
    actor Assinante
    participant Tela as :TelaAssinatura
    participant Ctrl as :AssinaturaController
    participant SMS as :ServicoSMS
    participant Assinantes as :Assinantes
    participant Catalogo as :CatalogoPlanos
    participant Cardapio as :Cardapio
    participant Assinatura as :Assinatura
    participant Plano as :Plano
    participant Pedido as :Pedido
    participant PagObj as :Pagamento
    participant Pagto as :ProcessadorPagamento
    participant Operadora as :OperadoraCartaoProxy
    participant Protocolo as :GeradorProtocolo

    %% Passos 1 a 4
    Assinante ->> Tela: informarCelular(celular)
    Tela ->> Ctrl: iniciarAssinatura(celular)
    Ctrl ->> SMS: enviarCodigo(celular)
    SMS -->> Ctrl: codigoEnviado
    Ctrl -->> Tela: solicitarCodigo()
    Assinante ->> Tela: informarCodigo(codigo)
    Tela ->> Ctrl: validarCodigo(codigo)
    Ctrl ->> SMS: validar(celular, codigo)
    SMS -->> Ctrl: valido : boolean

    alt FA1 — código inválido
        Ctrl -->> Tela: exibirErro("código inválido")
        Tela -->> Assinante: solicita nova tentativa
        Note over Ctrl,SMS: após 3 tentativas inválidas o ServicoSMS bloqueia a validação e o Controller chama enviarCodigo(celular) novamente
    else código válido
        Ctrl ->> Assinantes: obterOuCadastrar(celular)
        Assinantes -->> Ctrl: assinante : Assinante

        %% Passos 5 e 6
        Ctrl ->> Catalogo: listarPlanos()
        Catalogo -->> Ctrl: planos : List~Plano~
        Ctrl -->> Tela: exibirPlanos(planos)
        Assinante ->> Tela: selecionarPlano(plano)
        Tela ->> Ctrl: confirmarPlano(plano)
        Ctrl ->> Assinatura: create(assinante, plano)

        %% Passos 7 a 9
        Ctrl -->> Tela: solicitarPreferencias()
        Assinante ->> Tela: informarPreferencias(preferencias)
        Tela ->> Ctrl: registrarPreferencias(preferencias)
        Ctrl ->> Assinatura: definirPreferencias(preferencias)

        %% Passos 10 a 18
        loop para cada categoria em {PRATO_PRINCIPAL, ACOMPANHAMENTO, SOBREMESA}
            Ctrl ->> Cardapio: buscarPratos(categoria, plano, preferencias)
            Cardapio -->> Ctrl: pratos : List~Prato~
            Ctrl -->> Tela: exibirPratos(pratos, categoria)
            Assinante ->> Tela: selecionarPratos(selecionados, categoria)
            Tela ->> Ctrl: adicionarItens(selecionados, categoria)
            Ctrl ->> Assinatura: adicionarItensAoPedido(selecionados, categoria)
            Assinatura ->> Plano: getQuantidadeRefeicoes()
            Plano -->> Assinatura: limite : int
            Assinatura ->> Pedido: adicionarItens(selecionados, categoria, limite)
            Pedido -->> Assinatura: adicionado : boolean

            alt FA2 — adicionado = false (limite do plano excedido)
                Assinatura -->> Ctrl: false
                Ctrl -->> Tela: exibirErro("limite de refeições do plano excedido")
                Tela -->> Assinante: solicita ajuste da seleção
            end
        end

        %% Passo 19
        Ctrl ->> Assinatura: obterItensPedido()
        Assinatura ->> Pedido: obterComposicao()
        Pedido -->> Assinatura: itens : List~ItemPedido~
        Assinatura -->> Ctrl: itens
        Ctrl -->> Tela: exibirResumoPedido(itens)

        %% Passos 20 a 22
        Assinante ->> Tela: confirmarEndereco(endereco)
        Tela ->> Ctrl: registrarEndereco(endereco)
        Ctrl ->> Assinatura: definirEnderecoEntrega(endereco)

        %% Passos 23 e 24
        Ctrl ->> Assinatura: alterarStatus(AGUARDANDO_PAGAMENTO)
        Ctrl ->> Assinatura: calcularValorTotal()
        Assinatura ->> Plano: getValor()
        Plano -->> Assinatura: valor : BigDecimal
        Assinatura -->> Ctrl: valorTotal : BigDecimal
        Ctrl -->> Tela: exibirPagamento(valorTotal)

        %% Passos 25 a 28
        Assinante ->> Tela: informarDadosCartao(cartao)
        Tela ->> Ctrl: processarPagamento(cartao)
        Ctrl ->> Pagto: autorizar(cartao, valorTotal)
        Pagto ->> Operadora: solicitarAutorizacao(cartao, valorTotal)
        Operadora -->> Pagto: resultado : ResultadoAutorizacao
        Pagto -->> Ctrl: resultado
        Ctrl ->> Assinatura: registrarPagamento(resultado, valorTotal, cartao)
        Assinatura ->> PagObj: create(valorTotal, resultado, cartao)

        alt FA3 — pagamento não autorizado
            Ctrl -->> Tela: exibirErro("pagamento não autorizado")
            Tela -->> Assinante: solicita outro cartão ou encerra o processo
            Note over Assinatura: status permanece AGUARDANDO_PAGAMENTO; com novo cartão o fluxo retorna a processarPagamento(cartao)
        else pagamento autorizado
            %% Passos 29 a 32
            Ctrl ->> Assinatura: ativar()
            Assinatura ->> Pedido: aprovar()
            Ctrl ->> Protocolo: gerar()
            Protocolo -->> Ctrl: protocolo : String
            Ctrl ->> Assinatura: definirProtocolo(protocolo)
            Ctrl -->> Tela: exibirConfirmacao(assinatura)
            Tela -->> Assinante: mostrarConfirmacao()
        end
    end

<html>
<body>
<!--StartFragment--><h3 dir="ltr" style="">1.1 Estímulos gerados pelo Ator</h3>

<div dir="ltr" style="">
Passo | Estímulo do Assinante | Mensagem que dispara
-- | -- | --
1 | Informa o número de celular | informarCelular(celular)
3 | Informa o código recebido por SMS | informarCodigo(codigo)
6 | Seleciona o plano e confirma | selecionarPlano(plano)
8 | Informa as preferências alimentares | informarPreferencias(preferencias)
11, 14, 17 | Seleciona pratos, acompanhamentos e sobremesas | selecionarPratos(selecionados, categoria)
21 | Informa e confirma o endereço | confirmarEndereco(endereco)
25 | Informa os dados do cartão de crédito | informarDadosCartao(cartao)
-- | -- | --

<!--EndFragment-->
</body>
</html>

Resposta do sistema a cada estímulo: solicitarCodigo, exibirPlanos, solicitarPreferencias, exibirPratos, exibirResumoPedido, exibirPagamento e exibirConfirmacao, todas enviadas pelo Controller à tela.

<html>
<body>
<!--StartFragment--><h3 dir="ltr" style="">1.2 Objetos participantes</h3>

<div dir="ltr" style="">
Objeto | Estereótipo | Origem | Responsabilidade
-- | -- | -- | --
:TelaAssinatura | Boundary | Nova | Recebe os estímulos do Assinante e exibe as respostas
:AssinaturaController | Controller | Nova | Coordena o caso de uso; único destino dos estímulos vindos da tela
:ServicoSMS | Service | Nova | Envia e valida o código de confirmação (controla as 3 tentativas do FA1)
:Assinantes | Collection | Nova | Localiza ou cadastra o Assinante pelo celular
:CatalogoPlanos | Collection | Nova | Fornece os planos disponíveis
:Cardapio | Collection | Domínio | Filtra os pratos por categoria, plano e preferências
:Assinatura | Entity | Domínio | Guarda preferências, endereço, status, pagamentos e protocolo; dona do Pedido
:Plano | Entity | Domínio | Informa limite de refeições e valor
:Pedido | Entity | Domínio | Guarda os itens e valida o limite do plano
:Pagamento | Entity | Domínio | Registro de cada tentativa de cobrança
:ProcessadorPagamento | Processor | Nova | Orquestra a autorização do pagamento
:OperadoraCartaoProxy | Proxy | Nova | Representa a Operadora de Cartão de Crédito (ator secundário)
:GeradorProtocolo | Processor | Nova | Gera o número de protocolo

</div><!--EndFragment-->
</body>
</html>

1.3 Distribuição de estímulos entre objetos
Controller (GRASP): toda mensagem da tela vai para o AssinaturaController, que decide quem executa. A tela nunca fala com entidades.
Information Expert: quem tem a informação executa. O Plano informa limite e valor; o Pedido valida o limite; a Assinatura calcula o valor total porque conhece o plano.
Lei de Demeter: o Controller conversa com a Assinatura, e é ela quem aciona Pedido, Plano e Pagamento. Por isso obterItensPedido(), adicionarItensAoPedido() e registrarPagamento() existem na Assinatura, e o Controller não alcança o Pedido diretamente.
Baixo acoplamento com o ator secundário: o Controller só conhece o ProcessadorPagamento; o contato com a operadora fica isolado no proxy.
Criação (GRASP Creator): Assinatura cria o Pagamento (ela o agrega e tem os dados para inicializá-lo) e o Controller cria a Assinatura ao confirmar o plano.


***

<img width="869" height="733" alt="image" src="https://github.com/user-attachments/assets/f048a878-4c87-407b-8fc7-11894ddc8f76" />

A OperadoraCartaoProxy é a representação, no projeto, da classe de domínio OperadoraCartaoDeCredito: o domínio modela a operadora como conceito, o projeto a acessa por um proxy.

2.1 Classes de projeto novas geradas pelo diagrama de sequência

<html>
<body>
<!--StartFragment-->
Classe nova | Tipo | Por que surgiu
-- | -- | --
TelaAssinatura | Boundary | Alguém precisa receber os estímulos do ator e exibir as respostas (telas do protótipo)
AssinaturaController | Controller | Coordena o caso de uso e evita que a tela converse com entidades
ServicoSMS | Service | Envio e validação do código (passos 2 a 4) e contagem de tentativas do FA1
Assinantes | Collection | Localizar ou cadastrar o Assinante pelo celular
CatalogoPlanos | Collection | Reunir e listar os planos disponíveis (passo 5)
Cardapio | Collection | Reunir e filtrar os pratos (passos 10, 13 e 16); é o conceito de domínio que no projeto assume papel de coleção
ProcessadorPagamento | Processor | Isola a autorização do pagamento do Controller (passo 26)
OperadoraCartaoProxy | Proxy | Isola a integração com o ator secundário (passos 26 e 27)
GeradorProtocolo | Processor | Responsabilidade única de gerar o protocolo (passo 30)
ResultadoAutorizacao | Value Object | Transporta o retorno da operadora (aprovado e id da transação)

<!--EndFragment-->
</body>
</html>


***

3. Mapeamento: mensagens da sequência → métodos das classes

<html>
<body>
<!--StartFragment-->
Mensagem no diagrama de sequência | Classe que a recebe | Assinatura no diagrama de classes
-- | -- | --
informarCelular(celular) | TelaAssinatura | +informarCelular(celular: String)
iniciarAssinatura(celular) | AssinaturaController | +iniciarAssinatura(celular: String)
enviarCodigo(celular) | ServicoSMS | +enviarCodigo(celular: String)
solicitarCodigo() | TelaAssinatura | +solicitarCodigo()
informarCodigo(codigo) | TelaAssinatura | +informarCodigo(codigo: String)
validarCodigo(codigo) | AssinaturaController | +validarCodigo(codigo: String)
validar(celular, codigo) | ServicoSMS | +validar(celular: String, codigo: String): boolean
obterOuCadastrar(celular) | Assinantes | +obterOuCadastrar(celular: String): Assinante
listarPlanos() | CatalogoPlanos | +listarPlanos(): List<Plano>
exibirPlanos(planos) | TelaAssinatura | +exibirPlanos(planos: List<Plano>)
selecionarPlano(plano) | TelaAssinatura | +selecionarPlano(plano: Plano)
confirmarPlano(plano) | AssinaturaController | +confirmarPlano(plano: Plano)
create(assinante, plano) | Assinatura | construtor de Assinatura
solicitarPreferencias() | TelaAssinatura | +solicitarPreferencias()
informarPreferencias(preferencias) | TelaAssinatura | +informarPreferencias(preferencias: List<PreferenciaAlimentar>)
registrarPreferencias(preferencias) | AssinaturaController | +registrarPreferencias(preferencias: List<PreferenciaAlimentar>)
definirPreferencias(preferencias) | Assinatura | +definirPreferencias(preferencias: List<PreferenciaAlimentar>)
buscarPratos(categoria, plano, preferencias) | Cardapio | +buscarPratos(categoria: TipoItem, plano: Plano, preferencias: List<PreferenciaAlimentar>): List<Prato>
exibirPratos(pratos, categoria) | TelaAssinatura | +exibirPratos(pratos: List<Prato>, categoria: TipoItem)
selecionarPratos(selecionados, categoria) | TelaAssinatura | +selecionarPratos(selecionados: List<Prato>, categoria: TipoItem)
adicionarItens(selecionados, categoria) | AssinaturaController | +adicionarItens(selecionados: List<Prato>, categoria: TipoItem)
adicionarItensAoPedido(selecionados, categoria) | Assinatura | +adicionarItensAoPedido(selecionados: List<Prato>, categoria: TipoItem): boolean
getQuantidadeRefeicoes() | Plano | +getQuantidadeRefeicoes(): int
adicionarItens(selecionados, categoria, limite) | Pedido | +adicionarItens(pratos: List<Prato>, categoria: TipoItem, limite: int): boolean
obterItensPedido() | Assinatura | +obterItensPedido(): List<ItemPedido>
obterComposicao() | Pedido | +obterComposicao(): List<ItemPedido>
exibirResumoPedido(itens) | TelaAssinatura | +exibirResumoPedido(itens: List<ItemPedido>)
confirmarEndereco(endereco) | TelaAssinatura | +confirmarEndereco(endereco: Endereco)
registrarEndereco(endereco) | AssinaturaController | +registrarEndereco(endereco: Endereco)
definirEnderecoEntrega(endereco) | Assinatura | +definirEnderecoEntrega(endereco: Endereco)
alterarStatus(AGUARDANDO_PAGAMENTO) | Assinatura | +alterarStatus(status: StatusAssinatura)
calcularValorTotal() | Assinatura | +calcularValorTotal(): BigDecimal
getValor() | Plano | +getValor(): BigDecimal
exibirPagamento(valorTotal) | TelaAssinatura | +exibirPagamento(valorTotal: BigDecimal)
informarDadosCartao(cartao) | TelaAssinatura | +informarDadosCartao(cartao: CartaoDeCredito)
processarPagamento(cartao) | AssinaturaController | +processarPagamento(cartao: CartaoDeCredito)
autorizar(cartao, valorTotal) | ProcessadorPagamento | +autorizar(cartao: CartaoDeCredito, valor: BigDecimal): ResultadoAutorizacao
solicitarAutorizacao(cartao, valorTotal) | OperadoraCartaoProxy | +solicitarAutorizacao(cartao: CartaoDeCredito, valor: BigDecimal): ResultadoAutorizacao
registrarPagamento(resultado, valorTotal, cartao) | Assinatura | +registrarPagamento(resultado: ResultadoAutorizacao, valor: BigDecimal, cartao: CartaoDeCredito)
create(valorTotal, resultado, cartao) | Pagamento | construtor de Pagamento
exibirErro(mensagem) | TelaAssinatura | +exibirErro(mensagem: String)
ativar() | Assinatura | +ativar()
aprovar() | Pedido | +aprovar()
gerar() | GeradorProtocolo | +gerar(): String
definirProtocolo(protocolo) | Assinatura | +definirProtocolo(protocolo: String)
exibirConfirmacao(assinatura) | TelaAssinatura | +exibirConfirmacao(assinatura: Assinatura)
mostrarConfirmacao() | TelaAssinatura | +mostrarConfirmacao()

<!--EndFragment-->
</body>
</html>

Dentro de registrarPagamento, a Assinatura também chama Assinante.adicionarCartao(cartao), o que mantém a associação de domínio Assinante–CartaoDeCredito. Essa chamada interna não aparece no diagrama de sequência para não poluí-lo.


***

4. Mapeamento: relacionamentos da sequência → diagrama de classes

<html>
<body>
<!--StartFragment-->
Interação observada na sequência | Relacionamento no diagrama de classes | Tipo
-- | -- | --
TelaAssinatura envia todas as mensagens ao Controller | TelaAssinatura ..> AssinaturaController | Dependência
Controller cria a Assinatura e mantém a referência durante o caso de uso | AssinaturaController --> Assinatura | Associação (cria e gerencia)
Controller usa ServicoSMS, Assinantes, CatalogoPlanos, Cardapio, ProcessadorPagamento e GeradorProtocolo pontualmente, sem tê-los como parte | AssinaturaController ..> (cada um) | Dependência
ProcessadorPagamento chama o proxy só durante a autorização | ProcessadorPagamento ..> OperadoraCartaoProxy | Dependência
Proxy devolve um ResultadoAutorizacao | OperadoraCartaoProxy ..> ResultadoAutorizacao | Dependência
Assinantes, CatalogoPlanos e Cardapio mantêm coleções de objetos que existem independentemente | Assinantes o-- Assinante, CatalogoPlanos o-- Plano, Cardapio o-- Prato | Agregação
Assinatura consulta Plano.getQuantidadeRefeicoes() e getValor() | Assinatura --> Plano | Associação
Assinatura cria e delega ao Pedido, que não existe fora dela | Assinatura *-- Pedido | Composição
Pedido guarda os itens montados no loop de seleção | Pedido *-- ItemPedido | Composição
Cada ItemPedido aponta para um Prato já existente no cardápio | ItemPedido --> Prato | Associação
Assinatura guarda o endereço informado, exclusivo dela | Assinatura *-- Endereco | Composição
Assinatura cria um Pagamento a cada tentativa (inclusive reprovadas, como no FA3) | Assinatura o-- Pagamento (0..*) | Agregação
Pagamento guarda o cartão usado; Assinante.adicionarCartao mantém o cartão do assinante | Pagamento --> CartaoDeCredito, Assinante --> CartaoDeCredito | Associação
Assinatura.definirPreferencias(...) recebe tipos de preferência compartilhados | Assinatura -- PreferenciaAlimentar (0..* ↔ 0..*) | Associação
Assinante é obtido por Assinantes e ligado à Assinatura no create | Assinante --> Assinatura | Associação

<!--EndFragment-->
</body>
</html>


***

5. Correspondência com o protótipo

<html>
<body>
<!--StartFragment-->
Tela do protótipo | Trecho do diagrama de sequência
-- | --
ScreenAuth | informarCelular, enviarCodigo, informarCodigo, validar (FA1 como alerta de erro)
ScreenPlans | listarPlanos, exibirPlanos, selecionarPlano, confirmarPlano
ScreenPreferences | informarPreferencias, registrarPreferencias, definirPreferencias
ScreenMenu (3 abas) | loop de buscarPratos / exibirPratos / adicionarItens; FA2 como barra de cota cheia e botões desabilitados
ScreenCheckout | obterItensPedido, exibirResumoPedido, confirmarEndereco, registrarEndereco
ScreenPayment | calcularValorTotal, exibirPagamento, informarDadosCartao, autorizar, solicitarAutorizacao; FA3 como alerta e botão bloqueado
ScreenSuccess | ativar, aprovar, gerar, definirProtocolo, exibirConfirmacao

<!--EndFragment-->
</body>
</html>


***

