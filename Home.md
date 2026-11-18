# **Cenário de Uso: Assinar Plano de Refeições — Minha Refeição**

[Checklist_Autoavaliacao_Sequencia_Classes_Projeto (1).docx](https://github.com/user-attachments/files/33992247/Checklist_Autoavaliacao_Sequencia_Classes_Projeto.1.docx)

Os dois diagramas correspondem ao cenário de uso do enunciado, ao protótipo de telas e ao diagrama de classes de domínio. As classes de domínio (Assinante, Assinatura, Plano, PreferenciaAlimentar, Cardapio, Prato, Pedido, ItemPedido, Endereco, Pagamento, CartaoDeCredito, OperadoraCartaoDeCredito) viram classes de projeto com métodos, e a elas se somam as classes de projeto novas (Controller, Collection, Processors, Proxy e Boundary).

Por: Laura Yumi Rodrigues Shiguemori - RA: 10735619


***

## **1. Diagrama de Sequência**
<img alt="Diagrama de Sequência — Assinar Plano de Refeições" src="https://github.com/user-attachments/assets/5e3f577d-5085-4d77-ae47-7481e23ba31e" width="100%">

correção: O código Mermaid do diagrama de sequência não era renderizado: a Note do FA3
   continha ponto e vírgula (";"), que o Mermaid interpreta como separador de
   comandos e que causava erro de sintaxe. O ";" foi trocado por travessão ("—") e o
   diagrama foi regenerado como imagem (seção 1). O conteúdo do diagrama não mudou.


## **1.1 Estímulos gerados pelo Ator**

<img width="716" height="162" alt="image" src="https://github.com/user-attachments/assets/8f5f0835-f1af-45c0-972d-c354a17fcafa" />

Resposta do sistema a cada estímulo: solicitarCodigo, exibirPlanos, solicitarPreferencias, exibirPratos, exibirResumoPedido, exibirPagamento e exibirConfirmacao, todas enviadas pelo Controller à tela.


## **1.2 Objetos participantes**


<img width="850" height="298" alt="image" src="https://github.com/user-attachments/assets/cfe64668-7545-4537-9127-2aa548804de2" />


## **1.3 Distribuição de estímulos entre objetos**

- **Controller (GRASP):** toda mensagem da tela vai para o AssinaturaController, que decide quem executa. A tela não altera entidades: ela apenas recebe do Controller os dados a exibir (planos, pratos, itens do pedido, assinatura confirmada) e devolve ao Controller as escolhas do ator.
- **Information Expert:** quem tem a informação executa. O Plano informa limite e valor; o Pedido valida o limite; a Assinatura calcula o valor total porque conhece o plano.
- **Lei de Demeter:** o Controller conversa com a Assinatura, e é ela quem aciona Pedido, Plano e Pagamento. Por isso obterItensPedido(), adicionarItensAoPedido() e registrarPagamento() existem na Assinatura, e o Controller não alcança o Pedido diretamente.
- **Baixo acoplamento com o ator secundário:** o Controller só conhece o ProcessadorPagamento; o contato com a operadora fica isolado no proxy.
- **Criação (GRASP Creator):** Assinatura cria o Pagamento (ela o agrega e tem os dados para inicializá-lo) e o Controller cria a Assinatura ao confirmar o plano.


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

## **4. Mapeamento: relacionamentos da sequência → diagrama de classes**

<img width="1078" height="395" alt="image" src="https://github.com/user-attachments/assets/cc5bc087-455e-4c3f-8744-b401a7dc47be" />


***

## **5. Correspondência com o protótipo**

<img width="918" height="181" alt="image" src="https://github.com/user-attachments/assets/16d2b6f8-6946-417b-a123-c693ce1e2789" />


***

</details>