# Arquitetura e Camadas do Bitcoin
Guia prático para entender a camada base do Bitcoin, suas redes de pagamentos rápidos (Layer 2), sidechains e protocolos complementares.

---

## Comparativo Rápido

| Rede / Camada | O que é? (Analogia) | Tempo | Para que serve? | Trade-off (Ponto de atenção) |
| :--- | :--- | :--- | :--- | :--- |
| **1. On-Chain** | O **Cofre / Cartório** | ~30–60 min | Grandes valores e liquidação definitiva | Taxas mais altas; lento para o dia a dia |
| **2. Lightning** | A **Comanda de Bar / PIX** | Instantâneo | Compras diárias e micropagamentos | Exige gerenciar canais e liquidez |
| **3. Liquid** | O **Consórcio de Empresas** | ~1–2 min | Valores e ativos ocultos; Stablecoins (Tether/DePix) | Depende da confiança em uma federação |
| **4. Spark** | O **Vale-Moeda Digital** | Instantâneo | Pagamentos rápidos sem precisar gerenciar canais | Depende de servidores honestos |
| **5. Ark** | A **Conta Compartilhada** | Instantâneo | Pagamentos rápidos e baratos em lote | Saída de emergência exige esperar 24h |
| **6. DePix** | O **Real Digital (BRL)** | ~1 min | Rampa de PIX para o ecossistema Liquid/Bitcoin | Depende da empresa emissora (Eulen) |
| **7. Monero** | O **Dinheiro Vivo em Espécie** | ~20 min | Privacidade total por padrão | Moeda separada; atrito com corretoras |

---

## 1. On-Chain
A blockchain principal do Bitcoin funciona como um grande livro de registro público e imutável. Cada transação escrita aqui é permanente e garantida pelos mineradores do mundo todo.

* **Como pensar nela:** Como transferir um imóvel ou fazer uma liquidação entre grandes bancos.
* **Tempo de espera:** ~10 minutos por bloco (recomenda-se esperar de 30 a 60 minutos para transações de grande valor).
* **Vantagem:** Segurança máxima, sem intermediários e impossível de censurar.
* **Limitação:** Não foi feita para comprar cafezinho; o espaço nos blocos é limitado e as taxas podem subir quando a rede está congestionada.

---

## 2. Lightning Network
A Lightning é uma rede construída "por cima" do Bitcoin para permitir pagamentos instantâneos e com custo quase zero.

* **Como pensar nela:** Como abrir uma **comanda de bar**. Você coloca um valor na entrada (on-chain), consome e troca saldo instantaneamente com o bar (off-chain), e só fecha a conta final na saída (on-chain).
* **Vantagem:** Transações instantâneas (1 segundo) e taxas de frações de centavo.
* **Limitação:** Para receber pagamentos, sua carteira precisa de "liquidez de entrada" (capacidade no canal) e precisa estar conectada à internet.

---

## 3. Liquid Network
A Liquid é uma rede paralela (*sidechain*) conectada ao Bitcoin. Nela, 1 L-BTC equivale exatamente a 1 BTC travado na rede principal.

* **Como pensar nela:** Uma rede privada operada por um consórcio internacional de exchanges e empresas do setor.
* **Recursos principais:**
  * **Transações Confidenciais:** Oculta para o público os valores e os tipos de ativo transferidos. Os endereços de remetente e destinatário continuam visíveis na blockchain.
  * **Tokens e Stablecoins:** Suporta dólares digitais (USDT) e reais (DePix).
* **Limitação:** A segurança não depende de mineradores, mas sim da reputação do grupo de empresas que gerencia a rede.

---

## 4. Spark
O Spark é uma camada recente que permite transferir saldos de Bitcoin de forma instantânea sem a complexidade de abrir e fechar canais da Lightning.

* **Como pensar nele:** Em vez de mover o Bitcoin on-chain, os usuários transferem entre si a "chave de acesso" daquele saldo, com o apoio de servidores intermediários.
* **Vantagem:** Você pode receber pagamentos mesmo com a carteira offline e não precisa gerenciar liquidez.
* **Ponto de atenção:** Depende de operadores da rede descartarem com segurança as chaves antigas a cada envio.

---

## 5. Ark
O Ark permite que centenas de usuários dividam uma única transação na blockchain principal usando "fatias virtuais" chamadas VTXOs.

* **Como pensar nele:** Uma van de turismo onde várias pessoas dividem o custo do mesmo pedágio (a transação on-chain).
* **Vantagem:** Muito mais simples que a Lightning para o usuário comum, permitindo enviar e receber sem travar fundos em canais.
* **Segurança:** O servidor que coordena o lote nunca tem a posse dos seus bitcoins. Se ele sumir, você tem garantido o resgate do seu saldo na rede principal (com um prazo de espera de segurança).

---

## 6. DePix
O DePix é um token lastreado 1:1 no Real brasileiro emitido na Liquid Network.

* **Como funciona:** Você faz um PIX comum e recebe automaticamente DePix na sua carteira da Liquid.
* **Utilidade:** Permite entrar e sair do Real de forma rápida, privada e transacionar em camadas rápidas do Bitcoin.
* **Ponto de atenção:** Como toda stablecoin, existe o risco de confiar na empresa emissora (Eulen) para manter o dinheiro no banco de verdade.

---

## 7. Monero
O Monero não é uma camada do Bitcoin, mas sim uma criptomoeda independente focada 100% em anonimato.

* **Como pensar nele:** O equivalente digital a pagar com **notas de dinheiro em espécie**.
* **Como protege você:**
  * **Oculta o remetente:** Mistura a assinatura com várias outras falsas.
  * **Oculta o destinatário:** Cria um endereço descartável e invisível para cada recebimento.
  * **Oculta o valor:** Ninguém no explorador de blocos consegue ver quanto foi pago.
* **Fungibilidade:** Nenhuma moeda tem histórico público, logo nenhuma moeda é considerada "manchada" ou rastreável por governos.