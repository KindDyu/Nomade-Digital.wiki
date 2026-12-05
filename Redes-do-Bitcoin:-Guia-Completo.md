# Arquitetura e Camadas do Bitcoin

Documento de referência rápida sobre a camada base do Bitcoin, suas principais soluções de escalabilidade (Layer 2), sidechains federadas e protocolos complementares.

---

## Comparativo Rápido

| Rede | Tipo | Mecanismo Base | Velocidade | Trade-off Principal |
| :--- | :--- | :--- | :--- | :--- |
| **Bitcoin (BTC)** | Layer 1 | Proof of Work (PoW) | ~30–60 min | Baixa escalabilidade (3–7 TPS) |
| **Lightning Network** | Layer 2 | Canais de Pagamento (HTLC) | ~1 seg | Gestão de canais e liquidez de entrada |
| **Liquid Network** | Sidechain | Federação (15 Functionaries) | ~1–2 min | Confiança na federação (sem PoW) |
| **Spark** | Layer 2 | Statechains + FROST | Instantâneo | Dependência de descarte de chaves pelos operadores |
| **Ark** | Layer 2 | VTXOs (Commit-chain) | Instantâneo / Batch | Janela de timelock (24h) para saída unilateral |
| **DePix** | Token / L2 | Taproot Assets na Liquid | ~1 min | Risco de emissor centralizado (Eulen) |
| **Monero (XMR)** | Alt-L1 | CryptoNote / RandomX | ~20 min | Foco estrito em privacidade; atrito regulatório |

---

## 1. On-Chain (BTC) — Camada Base

A blockchain principal do Bitcoin funciona como a camada de liquidação final (*settlement*). Todas as transações confirmadas aqui são imutáveis e auditáveis publicamente.

* **Consenso:** Proof of Work (SHA-256).
* **Tempo de bloco:** ~10 minutos.
* **Throughput:** ~3–7 transações por segundo.
* **Finalidade:** 3 a 6 confirmações (~30–60 minutos para transações críticas).
* **Modelo contábil:** UTXO (Unspent Transaction Output).

**Trade-off de design:** O protocolo foi desenhado para maximizar descentralização e resistência à censura. Como o tamanho do bloco e o tempo de propagação são restritos, a escalabilidade para pagamentos cotidianos precisa acontecer em camadas superiores.

---

## 2. Lightning Network — Pagamentos Instantâneos (Layer 2)

Proposta em 2015 por Joseph Poon e Thaddeus Dryja, a Lightning é uma rede de canais de pagamento off-chain ancorada na blockchain principal.

### Como funciona
1. **Abertura:** Duas partes abrem um canal travando fundos em um endereço multisig 2-of-2 on-chain.
2. **Transferências:** As partes trocam transações não transmitidas atualizando o saldo do canal de forma quase instantânea.
3. **Roteamento:** Pagamentos entre nós sem canal direto são roteados por nós intermediários usando **HTLCs** (Hashed Timelock Contracts).
4. **Fechamento:** O estado final é transmitido à camada 1 em uma única transação de liquidação.

* **Pontos fortes:** Taxas quase nulas, confirmação instantânea e privacidade no roteamento off-chain.
* **Limitações:** Exige gerenciamento de liquidez de entrada (*inbound liquidity*), monitoramento contra tentativas de fraude no fechamento de canais e nós precisam estar online para receber.

---

## 3. Liquid Network — Sidechain Federada

Desenvolvida pela Blockstream (2018), a Liquid é uma sidechain atrelada ao Bitcoin via **two-way peg** (1 L-BTC = 1 BTC travado on-chain).

* **Consenso:** Federação de 15 membros (*functionaries*) com validação em round-robin.
* **Blocos:** Intervalo de ~1 minuto com finalidade determinística em 2 blocos.
* **Recursos nativos:**
  * **Confidential Transactions:** Oculta valores e tipos de ativos transacionados para observadores externos.
  * **Emissão de Ativos:** Suporte nativo a tokens, como stablecoins (USDT) e security tokens.

**Modelo de confiança:** A segurança não vem de mineradores PoW, mas da reputação e distribuição geográfica dos membros da federação.

---

## 4. Spark — Layer 2 via Statechains

Criado pela Lightspark (lançado em beta em 2025), o protocolo Spark utiliza o conceito de **statechains** com assinaturas de limiar **FROST** para transferir UTXOs sem precisar de canais de pagamento.

### Funcionamento
* O Bitcoin permanece no mesmo endereço on-chain durante as trocas.
* O que é transferido é a **capacidade de assinar o gasto do UTXO**, rotacionando chaves entre remetente, destinatário e um grupo de operadores.
* O esquema de assinatura é 2-de-2 (uma chave do usuário e uma compartilhada entre os operadores via FROST).

### Diferenças em relação à Lightning
* Não exige gestão de canais nem reserva de liquidez prévia.
* Permite recebimento de fundos mesmo se o destinatário estiver offline.
* Suporte nativo à emissão e circulação de tokens/stablecoins.
* **Premissa de confiança:** Pelo menos um operador do conjunto precisa apagar honestamente as chaves antigas a cada transferência.

---

## 5. Ark — Protocolo de UTXOs Virtuais (VTXOs)

Proposto por Burak Keceli (2023) e em mainnet desde 2026, o Ark introduz o conceito de **commit-chain** para o ecossistema Bitcoin.

```
[ UTXO Compartilhado On-Chain ]
            │
     ┌──────┴──────┐
  [ VTXO A ]    [ VTXO B ]  <-- Folhas da árvore (saldos dos usuários)
```

* **Estrutura:** Usuários compartilham um único UTXO on-chain por meio de uma árvore de transações off-chain. Cada usuário detém folhas dessa árvore, chamadas **VTXOs** (Virtual UTXOs).
* **Coordenação:** Um servidor (*Ark Service Provider* ou ASP) agrega e renova os lotes de VTXOs periodicamente, mas **não tem custódia** dos bitcoins.
* **Saída Unilateral:** Se o servidor ficar offline ou tentar censurar transações, qualquer usuário pode resgatar seus fundos on-chain de forma independente ao custo de $O(\log_2 n)$ transações (com timelock de 24 horas).

**Vantagem principal:** Resolve o problema de liquidez da Lightning e permite recebimento não interativo com custo on-chain diluído entre todos os participantes do lote.

---

## 6. DePix — Stablecoin de BRL na Liquid

O DePix é uma stablecoin lastreada 1:1 no Real Brasileiro emitida pela Eulen na Liquid Network, utilizando **Taproot Assets**.

* **Rampa Fiat:** O usuário envia um PIX e recebe tokens DePix na sua carteira de forma automatizada.
* **Privacidade:** Herda o mecanismo de *Confidential Transactions* da Liquid (valores e saldos ocultos na rede).
* **Interoperabilidade:** Pode ser transacionada e liquidada através de integrações com Spark, Arkade e Boltz Exchange.
* **Considerações de risco:** Exposição ao risco de custódia do emissor (Eulen) para a reserva em fiat e à governança da federação da Liquid.

---

## 7. Monero (XMR) — Privacidade por Padrão

Embora seja uma blockchain independente e não uma camada do Bitcoin, o Monero é frequentemente analisado como modelo de comparação para privacidade em nível de protocolo.

Diferente do modelo transparente/pseudônimo do Bitcoin, o Monero oculta todas as variáveis da transação por padrão na camada base:

* **Emissor:** Ocultado via **Ring Signatures** (mistura a assinatura real com assinaturas chamariz da rede).
* **Receptor:** Ocultado via **Stealth Addresses** (endereço descartável único gerado por transação).
* **Quantia:** Ocultada via **RingCT** com provas de conhecimento zero (Bulletproofs).
* **Rede:** Ocultação de IP na propagação via **Dandelion++**.

**Fungibilidade:** Por não ter histórico público rastreável, unidades de XMR não sofrem com risco de histórico "manchado" (*tainted coins*), mantendo a intercambiabilidade total entre quaisquer duas moedas.