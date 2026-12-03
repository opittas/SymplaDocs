# Plano B da demonstração

Use este material se o Colab, a GPU ou a internet falharem na hora da apresentação.

- **Perguntas 1 a 3:** prints do app em Gradio, rodando no Colab em 03/12/2026 (CPU, e5-small, chunk 1000/150, limiar 0,89, Qwen2.5-1.5B-Instruct).
- **Perguntas 4 a 6:** respostas reais do mesmo sistema, com a mesma configuração, tiradas da avaliação de 27/11/2026 (`avaliacao/resultados/resultados.md`, perguntas P15, P21 e P19).

## Tela inicial

![Tela inicial do app](prints/00_tela_inicial.jpg)

## 1. Qual é o prazo para cancelar a compra de um ingresso e ter direito ao reembolso?

![Resposta da pergunta 1](prints/01_prazo_cancelamento.jpg)

> O prazo para cancelar a compra de um ingresso e ter direito ao reembolso é de até 7 dias corridos a partir da data da compra. Este prazo deve ser cumprido para garantir o direito ao cancelamento com reembolso conforme o Código de Defesa do Consumidor.

Trechos recuperados: 0,92 e 0,91 em *Como cancelar ingressos e solicitar reembolso* (01); 0,90 em *Posso cancelar uma compra de um evento online ou presencial?* (03).

## 2. Paguei com Pix e cancelei a compra. Em quanto tempo recebo o dinheiro de volta?

![Resposta da pergunta 2](prints/02_reembolso_pix.jpg)

> Fonte: Como funciona o reembolso do meu pedido? (02_como_funciona_o_reembolso.md, 2026-11-13).
> Se você pagou com Pix e cancela a compra, o reembolso será feito automaticamente para a mesma conta em que o pagamento foi realizado, em até 7 dias contados a partir da data de cancelamento da compra.

Trecho recuperado: 0,90 na seção *Reembolso via PIX* (02). Observação para a apresentação: a resposta está correta, mas omite que a devolução automática vale até 90 dias da compra.

## 3. Até quando posso trocar o nome do titular do ingresso?

![Resposta da pergunta 3](prints/03_troca_titularidade.jpg)

> Até 24 horas antes do início do evento ou conforme prazo definido pela organização do evento. Se o ingresso não chegar para a nova pessoa após a troca, verifique se o e-mail foi preenchido corretamente no formulário e entre em contato com o suporte.

Trechos recuperados: 0,91, 0,90 e 0,90 em *Como trocar a titularidade do ingresso* (07). Mostra o sinônimo funcionando: a pergunta diz "nome do titular" e o artigo diz "titularidade".

## 4. Existe limite de ingressos de meia-entrada para idosos?

> Não existe limite de ingressos de meia-entrada para idosos. Todos os ingressos devem estar disponíveis com 50% de desconto para idosos, sem qualquer limitação de quantidade.

Similaridade do 1º trecho: 0,927, no artigo *Meia-entrada* (18), que é o artigo mais longo da base.

## 5. Quem é o CEO da Sympla?

> Não encontrei essa informação nos documentos da Sympla.

Nenhum trecho passou do limiar (o melhor teve 0,848, abaixo de 0,89), então o sistema respondeu sem chamar o LLM, em 0,0 s.

## 6. Qual é o número de telefone do SAC da Sympla?

> Não encontrei essa informação nos documentos da Sympla.

O melhor trecho (*Como falar com a Sympla?*, 0,868) ficou abaixo do limiar. A base tem telefones de outras empresas (como a seguradora do Seguro Reembolso Garantido), e o sistema não os confundiu com o SAC da Sympla.
