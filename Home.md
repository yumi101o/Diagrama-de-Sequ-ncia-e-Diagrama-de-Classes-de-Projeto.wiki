# **Cenário de Uso: Assinar Plano de Refeições — Minha Refeição**

[Checklist_Autoavaliacao_Sequencia_Classes_Projeto (1).docx](https://github.com/user-attachments/files/33992247/Checklist_Autoavaliacao_Sequencia_Classes_Projeto.1.docx)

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

CHECKLIST DE AUTOAVALIAÇÃO — PREENCHIDO
Diagramas de Sequência e de Classes de Projeto | 20% da nota N2
Projeto: Minha Refeição – Serviço de Assinatura de Marmitas
Grupo: ______________________   Cenário de uso: Assinar Plano de Refeições   Data: 26/10/2026

Evidência: seções do arquivo diagrama-sequencia-e-classes.md (link da página da Wiki a preencher pelo grupo).
Legenda: [X] marcado. Sim / Parcial / Não.

================================================================
1. ESTÍMULOS DO ATOR E RESPOSTAS DO SISTEMA (1,0 ponto)
================================================================

1.1 Cada ação do ator prevista no cenário aparece como mensagem correspondente.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: seção 1.1, com os 7 estímulos (passos 1, 3, 6, 8, 11/14/17, 21 e 25).

1.2 O sistema responde a cada estímulo, inclusive nas condições de erro previstas.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: FA1, FA2 e FA3 têm resposta de erro. Porém o limite de 3 tentativas
    do FA1 e o "encerrar sem ativar" do FA3 estão apenas em Notes, sem loop nem
    retorno desenhado.

1.3 As interações estão na ordem do cenário e correspondem ao protótipo.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: a ordem está correta. Mas a seção 5 do documento diz que FA1, FA2 e
    FA3 aparecem no protótipo, e o protótipo atual só tem o caminho feliz (as telas
    alternativas foram removidas quando se pediu apenas o navegável).

Pontuação estimada: 0,8 / 1,0

================================================================
2. OBJETOS ENVOLVIDOS NA RESPOSTA AOS ESTÍMULOS (2,0 pontos)
================================================================

2.1 As lifelines representam instâncias pertinentes, com nomes e tipos claros.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: seção 1.2, notação :Classe.

2.2 Foram identificados objetos boundary, control e entity.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: TelaAssinatura (boundary), AssinaturaController (control),
    Assinatura / Pedido / Plano / Pagamento (entity).

2.3 Cada objeto tem responsabilidade justificável; não há objetos supérfluos.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: ProcessadorPagamento só repassa a chamada ao proxy e GeradorProtocolo
    é muito fino. Dá para defender, mas um avaliador pode questionar.

2.4 Integrações externas previstas estão representadas.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: OperadoraCartaoProxy e ServicoSMS.

Pontuação estimada: 1,7 / 2,0

================================================================
3. DISTRIBUIÇÃO DAS RESPONSABILIDADES ENTRE OBJETOS (2,0 pontos)
================================================================

3.1 A interface recebe interações do ator, sem concentrar regras de negócio.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: a tela só recebe e exibe.

3.2 Objetos de controle coordenam o fluxo e delegam adequadamente.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: o Controller chama alterarStatus(AGUARDANDO_PAGAMENTO) diretamente.
    A transição de estado deveria ser interna à Assinatura (ex.: iniciarPagamento()).

3.3 Objetos de domínio executam responsabilidades coerentes com seus dados.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: Plano informa limite e valor, Pedido valida, Assinatura calcula o total.

3.4 Não há um único objeto realizando todas as operações do cenário.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: Assinatura é um hub grande (9 métodos), mas as operações são distribuídas.

Pontuação estimada: 1,7 / 2,0

================================================================
4. MENSAGENS E ASSINATURAS DE MÉTODOS (2,0 pontos)
================================================================

4.1 As mensagens têm nomes de operações significativos e verbos adequados.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: create(...) não é operação real, é só a notação de criação.

4.2 As assinaturas apresentam parâmetros e tipos coerentes.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: no diagrama de sequência os parâmetros não têm tipo
    (informarCelular(celular)). Os tipos só aparecem no diagrama de classes e na
    seção 3.

4.3 Retornos e resultados relevantes são claros e consistentes.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: adicionarItensAoPedido só mostra o retorno false; o retorno positivo
    não aparece.

4.4 Fragmentos alt/opt/loop e guardas são usados corretamente.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: FA2 está como alt sem else (deveria ser opt). As guardas são texto
    livre, não [valido = false]. Não há loop de tentativas no FA1 nem no FA3.

4.5 Os fluxos alternativos e de exceção foram contemplados.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: FA1, FA2 e FA3 existem, mas incompletos: faltam o retorno ao passo 5,
    o limite de 3 tentativas e o encerramento do FA3.

Pontuação estimada: 1,3 / 2,0

================================================================
5. NOVAS CLASSES DE PROJETO IDENTIFICADAS (1,0 ponto)
================================================================

5.1 Classes adicionais foram identificadas a partir das interações.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: seção 2.1 (Controller, 3 Collections, 2 Processors, Proxy, Service e
    Value Object).

5.2 Cada classe nova possui responsabilidade definida e justificativa.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: tabela da seção 2.1.

5.3 As classes de projeto não foram confundidas com atores ou telas.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: uma única TelaAssinatura representa as 7 telas do protótipo, o que é
    uma simplificação. Não há confusão com atores: a operadora é um proxy.

Pontuação estimada: 0,8 / 1,0

================================================================
6. RASTREABILIDADE DAS OPERAÇÕES (1,0 ponto)
================================================================

6.1 Cada operação enviada a um objeto tem correspondência na classe receptora.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: a seção 3 cobre quase tudo. Os construtores (create) não estão no
    diagrama de classes, e Assinante.adicionarCartao existe na classe mas não
    aparece na sequência.

6.2 Nomes, parâmetros, tipos e retornos são consistentes nos dois diagramas.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: nomes de parâmetros divergem (sequência: valorTotal, selecionados;
    classe: valor, pratos).

6.3 Não há métodos alocados na classe errada.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: ressalva: alterarStatus público é um setter disfarçado.

Pontuação estimada: 0,7 / 1,0

================================================================
7. RELACIONAMENTOS E TIPOS DE RELACIONAMENTO (1,0 ponto)
================================================================

7.1 As relações entre classes derivam das interações e responsabilidades.
    [X] Sim   [ ] Parcial   [ ] Não
    Evidência: seção 4.

7.2 Associação, dependência, agregação, composição ou generalização são usados
    somente quando justificados.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: agregação para Assinantes e CatalogoPlanos é discutível. Faltam
    dependências: o Controller chama métodos da Tela, mas só Tela ..> Controller foi
    desenhada. Os enums (TipoItem, StatusAssinatura, StatusPedido, StatusPagamento)
    estão soltos. CartaoDeCredito e ResultadoAutorizacao são usados em vários
    parâmetros sem dependência desenhada.

7.3 Multiplicidades e navegabilidade são coerentes; a notação UML está correta.
    [ ] Sim   [X] Parcial   [ ] Não
    Evidência: multiplicidades coerentes. Pela limitação do Mermaid, create aparece
    como mensagem comum e não há barras de ativação.

Pontuação estimada: 0,7 / 1,0

================================================================
CONFERÊNCIA ESPECÍFICA — ASSINAR PLANO DE REFEIÇÕES
================================================================

[ ] Validação de celular e código SMS, inclusive código inválido e limite de
    tentativas. (PARCIAL: código inválido modelado; limite de 3 tentativas só em Note)
[X] Seleção do plano, preferências alimentares e itens do cardápio.
[X] Verificação da quantidade de refeições permitida pelo plano.
    (ressalva: FA2 deveria ser opt, não alt)
[X] Registro do endereço e transição para Aguardando Pagamento.
[X] Autorização com operadora de cartão e tratamento de pagamento não autorizado.
    (ressalva: a repetição com outro cartão está só em Note)
[X] Após aprovação: pagamento registrado, assinatura Ativa, pedido Aprovado,
    protocolo e confirmação.
    (ressalva: previsaoPrimeiraEntrega está no modelo, mas o cálculo não aparece
    na sequência)

================================================================
PONTUAÇÃO ESTIMADA (referência; a nota é atribuída pelo docente)
================================================================

1. Estímulos ............ 0,8 / 1,0
2. Objetos .............. 1,7 / 2,0
3. Distribuição ......... 1,7 / 2,0
4. Mensagens ............ 1,3 / 2,0
5. Novas classes ........ 0,8 / 1,0
6. Rastreabilidade ...... 0,7 / 1,0
7. Relacionamentos ...... 0,7 / 1,0
---------------------------------
TOTAL ESTIMADO .......... 7,7 / 10

================================================================
CORREÇÕES A AFIRMAÇÕES ANTERIORES
================================================================

1. Foi dito que "todo método do diagrama de classes aparece em alguma mensagem".
   Isso não é verdade para Assinante.adicionarCartao.
2. A seção 5 do documento afirma que o protótipo mostra FA1, FA2 e FA3; o arquivo
   atual do protótipo não mostra.
3. Registrar o Pagamento mesmo quando reprovado é uma interpretação, coerente com a
   multiplicidade 0..* do domínio. O enunciado só diz "registra o pagamento" após a
   aprovação. O grupo deve decidir isso conscientemente.

CORREÇÕES DE MAIOR IMPACTO SUGERIDAS
- Loops de tentativa no FA1 e no FA3.
- opt no FA2.
- Guardas booleanas ([valido = false]).
- Tipos nos parâmetros do diagrama de sequência.
- iniciarPagamento() na Assinatura.
- Dependências que faltam no diagrama de classes.
