# Integrações bancárias em um ERP: boleto, PIX, PIX Automático e TED

**Visão sênior de desenho.** Este texto descreve uma arquitetura de integração bancária para um ERP, usando o Santander como referência. É o desenho do que será implementado, não um relato de algo já em produção.

A ideia central é simples: emitir a cobrança é a parte fácil. O trabalho de engenharia está em confirmar o recebimento sem dar baixa errada, sem duplicar título e sem tratar um aviso do banco como prova de pagamento.

## 1. O problema que a integração resolve

Um ERP de operação costuma chegar até a conta a receber e parar no boleto impresso. O registro no banco ainda depende de arquivo de remessa, de outro sistema ou do internet banking. A baixa depende de retorno, de planilha ou de alguém olhando o extrato.

Isso funciona enquanto o volume é baixo. Com centenas de títulos por dia, o custo aparece em três lugares:

- título emitido duas vezes, com nosso número diferente, porque dois sistemas numeram ao mesmo tempo;
- pagamento avisado e baixa feita antes da liquidação, e depois estornado;
- crédito na conta que ninguém consegue ligar ao título, principalmente quando o cliente paga por TED.

A integração por API não elimina esses riscos. Ela só os torna tratáveis, se o desenho separar emissão, aviso e confirmação.

## 2. Cada meio de cobrança confirma de um jeito

Não existe "a API do banco". Existem produtos diferentes, com identificadores e garantias diferentes.

| Meio | O que o sistema emite | Como o recebimento aparece | Grau de confiança |
| --- | --- | --- | --- |
| Boleto registrado | Boleto no convênio de cobrança, com código de barras e linha digitável | Webhook de pagamento ou estorno | O aviso por linha digitável pode ser só intenção de pagamento. Reconsultar o título antes da baixa financeira. |
| Boleto SX | O mesmo boleto, com QR PIX | Webhook. Pago pelo QR, o aviso tende a ser definitivo; pago pela linha, segue a regra do boleto | Alto quando pago pelo QR; condicionado quando pago pela linha |
| PIX cobrança | QR dinâmico ou copia e cola, com `txid` | Webhook da chave PIX e consulta por `txid` | Alto. O `txid` liga o pagamento à cobrança |
| PIX Automático | Recorrência autorizada previamente pelo pagador, depois cobranças agendadas | Webhooks de recorrência e de cobrança recorrente | Alto, depois que a autorização existe. Não serve para cobrança avulsa |
| TED | Instrução de pagamento enviada ao cliente, em geral por e-mail | Não há webhook de TED recebida documentado. O crédito aparece no extrato | Médio. A TED não carrega um identificador da cobrança tão estável quanto o `txid` |

PIX Automático e PIX cobrança não são a mesma coisa. O primeiro é débito recorrente, autorizado uma vez pelo pagador no banco dele. O segundo é uma cobrança avulsa, paga pelo QR a cada vez. O Boleto SX junta boleto e PIX no mesmo documento.

A TED continua útil quando o cliente exige transferência. Ela não deve ser o padrão de confirmação automática. Quando o cliente aceita, PIX cobrança ou Boleto SX fecham o ciclo com identificador e webhook.

## 3. Arquitetura

![Arquitetura da integração bancária Santander no Else ERP](diagrama-arquitetura.png)

O ERP não fala com o banco a partir da tela. A tela pede uma cobrança. Um serviço de cobrança decide o meio, chama o cliente do banco e grava o estado. O banco avisa depois, por webhook, ou o crédito aparece no extrato. A baixa financeira passa por um único serviço, o mesmo da baixa manual.


### O que cada peça garante

**Configuração por conta bancária.** Convênio, ambiente, chave PIX e certificado pertencem a uma conta, não ao sistema inteiro. Um ERP multiempresa não pode ter uma credencial global do Santander.

**Cliente HTTP.** Autentica com certificado de cliente (mTLS) e OAuth2 `client_credentials`. Guarda o token até perto de expirar. Separa hosts de cobrança, PIX e extrato, porque eles não são o mesmo serviço. Tem modo mock, para o desenvolvimento não depender do banco. Só repete chamada em falha de rede ou erro 5xx, e só quando a operação é idempotente.

**Endpoint de webhook.** É público, dedicado e protegido por HTTPS e por um segredo longo na rota, um por conta. Ele grava o aviso e responde rápido. Não dá baixa.

**Jobs.** Processam a fila, reconsultam o banco, confirmam no dia útil seguinte o boleto pago por linha digitável, importam extrato e acompanham a validade do certificado.

**Baixa única.** Baixa manual, webhook confirmado e conciliação de extrato usam a mesma regra. Duas regras de baixa viram dois saldos.

## 4. O webhook é gatilho, não prova

O fluxo de confirmação de boleto e PIX é este:

![Sequência de confirmação de boleto e PIX](diagrama-confirmacao.png)


Regras que evitam baixa indevida:

1. O aviso é gravado antes de qualquer efeito financeiro.
2. A baixa só ocorre depois de consultar o banco pela API autenticada.
3. Boleto pago por linha digitável pode ser estornado no mesmo dia. A liquidação se confirma no dia útil seguinte, se não houver estorno.
4. Pagamento pelo QR do Boleto SX e PIX com `txid` podem ser tratados como definitivos depois da reconsulta.
5. Aviso repetido não gera segunda baixa. A chave combina o conteúdo do aviso, o identificador da cobrança, o tipo de evento e a data de pagamento.
6. Se o registro chegou ao banco e o ERP caiu antes de gravar, a recuperação é reconsultar pelo identificador já enviado. Não é registrar de novo.

## 5. TED: cobrar por e-mail, confirmar pelo extrato

Cobrar por TED é possível. O sistema monta valor, vencimento, dados da conta e uma referência, e envia isso ao cliente. O que não foi encontrado é um webhook do Santander para crédito de TED recebido. Os webhooks documentados cobrem liquidação de boleto, QR do Boleto SX e PIX.

O alerta por e-mail do banco avisa o titular da conta. Não é um evento para o sistema. Ler essa caixa é frágil.

A confirmação vem da API de Saldo e Extrato, consultada em intervalos. O motor de conciliação tenta casar o crédito com uma cobrança em aberto.

![Conciliação de créditos do extrato, inclusive TED](diagrama-conciliacao-ted.png)


A baixa automática só vale quando há um único candidato e o documento do pagador confere. Valor igual de clientes diferentes, pagamento agrupado, pagamento parcial ou pagador diferente do sacado vão para conferência. Um crédito não é dividido entre títulos automaticamente.

## 6. Estados da cobrança

A cobrança bancária tem vida própria, separada do título financeiro.

![Estados da cobrança bancária](diagrama-estados.png)


As transições andam só para frente, cada uma deixa um evento, e a linha é travada para duas confirmações não baixarem o mesmo título.

## 7. Segurança e operação

- O certificado e o Client Secret ficam fora do repositório. O banco de dados guarda a referência, não o segredo.
- Log de chamada ao banco mascara autorização, token, segredo e documento do pagador.
- Sandbox e mock são o ambiente de desenvolvimento. Produção, registro real e envio real de e-mail são decisões explícitas.
- Em produção, o ambiente de teste da API de Cobrança valida sem registrar o boleto, mas pode consumir o identificador do dia. Não é um sandbox gratuito de chamadas.
- A URL que recebe webhook precisa ser pública, com TLS válido. Isso é infraestrutura, não só código.
- Certificado tem validade. O job avisa antes de vencer, porque a integração cai inteira quando o certificado expira.
- Na virada, o sistema antigo e o ERP não podem numerar o mesmo convênio ao mesmo tempo sem uma regra de faixa ou uma data de corte.

## 8. Ordem de implantação

1. Configuração por conta, cliente com mock e sandbox, e endpoint que só recebe e grava webhook.
2. Boleto registrado: emitir, consultar, alterar, baixar no banco, PDF, webhook seguido de reconsulta.
3. Boleto SX e PIX cobrança, com conciliação por `txid`.
4. PIX Automático, somente se houver cobrança recorrente e o produto estiver contratado.
5. TED por e-mail e conciliação pelo extrato, com fila de conferência.
6. Produção em piloto pequeno, com reversão combinada, e só então a virada.

Essa ordem coloca primeiro o que dá para testar sem dinheiro real, e deixa por último o meio que menos se confirma sozinho.

## 9. O que um desenho sênior deixa explícito

- Webhook não baixa título.
- Identificador da cobrança vale mais do que valor e data.
- Idempotência é persistida junto da cobrança, não só na requisição da tela.
- Conciliação ambígua é fila de trabalho, não heurística agressiva.
- Meio sem identificador, como a TED, não deve ser vendido como confirmação automática por webhook.
- Detalhe de contrato do banco que não foi lido na documentação oficial fica marcado como não verificado, e não entra como fato de implementação.

## Referências

- [Portal do Desenvolvedor Santander](https://developer.santander.com.br/)
- [Guia da API de Cobrança Santander v2.2](https://tgameajuda.com/tgamanuais/uploads/Financeiro/PDF/user_guide_api_de_cobranca_pt_br_v2_2_08_08_23_0.pdf), cópia de terceiro; preferir a versão do portal oficial.
- [Layout PIX Automático CNAB 750](https://cms.santander.com.br/sites/WPS/documentos/arq-layout-pix/26-05-19_173450_arquivo-eletronico-pix-automatico-multibanco-layout-cnab-750-v7.pdf)

Alguns detalhes de endpoint de PIX, PIX Automático e extrato ainda precisam ser confirmados na documentação oficial antes da implementação. Este texto não os trata como contrato fechado.
