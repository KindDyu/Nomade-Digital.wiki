#### On-Chain (BTC)
> Transações registradas diretamente na blockchain do Bitcoin e protegidas pelo consenso de Proof of Work. Os blocos são produzidos, em média, a cada 10 minutos, mas o tempo de confirmação e as taxas variam conforme as condições da rede.
> **Pontos fortes:** liquidação na rede principal, sem depender de uma federação de segunda camada.
> **Limitações:** transações são públicas, as taxas podem variar e confirmações não devem ser tratadas como reversíveis.

#### Lightning
> Rede de pagamentos construída sobre Bitcoin. Os canais permitem realizar pagamentos sem registrar cada operação individualmente na blockchain; abrir ou fechar um canal pode envolver uma transação on-chain. <br/>
> **Pontos fortes:** pode ser conveniente para pagamentos frequentes e de menor valor. <br/>
> **Limitações:** a experiência depende de liquidez, roteamento, carteira e taxas. Pagamentos não são sempre instantâneos nem gratuitos.

#### Liquid (L-BTC)
> Sidechain do Bitcoin operada por uma federação. O L-BTC é usado para movimentar valor e pagar taxas na rede, que também suporta outros ativos. Confidential Transactions podem ocultar valores e tipos de ativo, mas não tornam toda a atividade invisível. <br/>
> **Pontos fortes:** suporta ativos emitidos na rede e pode oferecer confirmações mais frequentes. <br/>
> **Limitações:** depende do modelo federado; taxas e condições variam conforme a rede e a carteira.

#### Spark
> Infraestrutura de pagamentos sobre Bitcoin que usa mecanismos de assinatura distribuída, incluindo FROST. As garantias dependem da implementação, dos operadores participantes e da carteira utilizada. <br/>
> **Pontos fortes:** busca simplificar pagamentos e a movimentação de ativos sem exigir a gestão direta de canais Lightning tradicionais. <br/>
> **Limitações:** verifique os ativos compatíveis, os operadores envolvidos, as taxas e como funciona a saída para Bitcoin.

#### Ark
> Protocolo de pagamentos que utiliza VTXOs, ou UTXOs virtuais, e rodadas coordenadas. O usuário não precisa administrar um canal Lightning tradicional, mas o funcionamento depende de um servidor ou operador. <br/>
> **Pontos fortes:** busca simplificar pagamentos e reduzir a necessidade de gerir canais. <br/>
> **Limitações:** VTXOs têm prazo de validade e podem exigir renovação ou saída antes do vencimento. As condições variam conforme a implementação.

#### DePix
> Ativo emitido na Liquid Network. Carteiras compatíveis com a Liquid podem armazenar e transacionar DePix; confira a compatibilidade e as condições da carteira antes de usar.

> “Camada 2”, “sidechain”, “instantâneo” e “sem custódia” não são, por si só, garantias de segurança. Compare o modelo de confiança, os custos e as condições de saída de cada rede.
