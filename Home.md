# **Cenário de Uso: Assinar Plano de Refeições — Minha Refeição**

Os dois diagramas correspondem ao cenário de uso do enunciado, ao protótipo de telas e ao diagrama de classes de domínio. As classes de domínio (Assinante, Assinatura, Plano, PreferenciaAlimentar, Cardapio, Prato, Pedido, ItemPedido, Endereco, Pagamento, CartaoDeCredito, OperadoraCartaoDeCredito) viram classes de projeto com métodos, e a elas se somam as classes de projeto novas (Controller, Collection, Processors, Proxy e Boundary).

Os blocos Mermaid podem ser colados direto em uma página da Wiki do GitHub, que os renderiza.

Por: Laura Yumi Rodrigues Shiguemori - RA: 10735619


***

## **1. Diagrama de Sequência**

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


## **1.1 Estímulos gerados pelo Ator**

<img width="716" height="162" alt="image" src="https://github.com/user-attachments/assets/8f5f0835-f1af-45c0-972d-c354a17fcafa" />

Resposta do sistema a cada estímulo: solicitarCodigo, exibirPlanos, solicitarPreferencias, exibirPratos, exibirResumoPedido, exibirPagamento e exibirConfirmacao, todas enviadas pelo Controller à tela.


## **1.2 Objetos participantes**


<img width="850" height="298" alt="image" src="https://github.com/user-attachments/assets/cfe64668-7545-4537-9127-2aa548804de2" />


**## 1.3 Distribuição de estímulos entre objetos**

Controller (GRASP): toda mensagem da tela vai para o AssinaturaController, que decide quem executa. A tela nunca fala com entidades.
Information Expert: quem tem a informação executa. O Plano informa limite e valor; o Pedido valida o limite; a Assinatura calcula o valor total porque conhece o plano.
Lei de Demeter: o Controller conversa com a Assinatura, e é ela quem aciona Pedido, Plano e Pagamento. Por isso obterItensPedido(), adicionarItensAoPedido() e registrarPagamento() existem na Assinatura, e o Controller não alcança o Pedido diretamente.
Baixo acoplamento com o ator secundário: o Controller só conhece o ProcessadorPagamento; o contato com a operadora fica isolado no proxy.
Criação (GRASP Creator): Assinatura cria o Pagamento (ela o agrega e tem os dados para inicializá-lo) e o Controller cria a Assinatura ao confirmar o plano.


***

# **2. Diagrama de Classes de Projeto**


<img width="869" height="733" alt="image" src="https://github.com/user-attachments/assets/f048a878-4c87-407b-8fc7-11894ddc8f76" />

A OperadoraCartaoProxy é a representação, no projeto, da classe de domínio OperadoraCartaoDeCredito: o domínio modela a operadora como conceito, o projeto a acessa por um proxy.

## **2.1 Classes de projeto novas geradas pelo diagrama de sequência**

<img width="874" height="239" alt="image" src="https://github.com/user-attachments/assets/038e701d-52c3-46c1-94d4-b13d9a2d1bda" />


***

## **3. Mapeamento: mensagens da sequência → métodos das classes**

<img width="1194" height="511" alt="image" src="https://github.com/user-attachments/assets/d81ec7c3-2d0a-46e4-bacc-70ca69cd44b4" />

<img width="1192" height="423" alt="image" src="https://github.com/user-attachments/assets/16e4e86c-01af-47f5-9af4-10a824283d8e" />


Dentro de registrarPagamento, a Assinatura também chama Assinante.adicionarCartao(cartao), o que mantém a associação de domínio Assinante–CartaoDeCredito. Essa chamada interna não aparece no diagrama de sequência para não poluí-lo.


***

**## 4. Mapeamento: relacionamentos da sequência → diagrama de classes**

<img width="1078" height="395" alt="image" src="https://github.com/user-attachments/assets/cc5bc087-455e-4c3f-8744-b401a7dc47be" />


***

5. Correspondência com o protótipo

<img width="918" height="181" alt="image" src="https://github.com/user-attachments/assets/16d2b6f8-6946-417b-a123-c693ce1e2789" />


***

