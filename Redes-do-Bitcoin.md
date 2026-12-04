#### On-Chain (BTC) — O Cofre
A rede principal (Layer 1). Segurança máxima via Proof of Work, ~10 minutos por bloco, 3-7 transações por segundo. É onde o Bitcoin nasceu em 2009. **Serve para guardar valor a longo prazo** — é o "ouro digital". Ninguém pode congelar, reverter ou censurar.

#### Lightning (Sats) — Pagamentos Instantâneos
Camada 2 mais madura (desde 2015). Canais de pagamento multisig onde as transações ocorrem off-chain; só a abertura e fechamento vão para a blockchain. **Instantâneo (<1s), quase gratuito (<$0,01)**. +17.000 nós, ~4.900 BTC de capacidade. **Serve para pagamentos do dia a dia e micropagamentos**.

#### Liquid (L-BTC) — Sidechain Rápida e Privada
Blockchain paralela (não é Layer 2) criada pela Blockstream em 2018. Blocos de 1 minuto, taxa fixa de ~R$ 0,05, **Confidential Transactions** (ninguém vê valores nem tipos de ativo). Suporta múltiplos ativos (L-BTC, DePix, USDT) na mesma carteira. Operada por federação de 15+ empresas. **Serve para uso diário, comércio e privacidade**.

#### Spark — Stablecoins Nativas no Bitcoin
Layer 2 da Lightspark (David Marcus, ex-PayPal), em beta desde 2025. Usa **statechains** e FROST: o dinheiro não se move, o que muda é quem tem a chave do cofre. **Instantâneo e gratuito dentro da rede**. Suporta USDT e USDB nativos. Modelo 1-de-n (basta 1 operador honesto). **Serve para stablecoins e pagamentos instantâneos sem canais**.

#### Ark — Onboarding Sem Canais
Layer 2 proposta em 2023 por Burak. Usa **UTXOs compartilhados** e **VTXOs** (UTXOs virtuais). Sem abrir canais, sem liquidez prévia, sem nó online. Saída unilateral garantida. ⚠️ **VTXO expira** — se não renovar, pode perder o saldo. Dois projetos: **Arkade** (US 5,2M) e **Bark** (US 5,1M). **Serve como ponte de entrada/saída, não como cofre**.


#### 📊 Tabela Rápida
Rede | Velocidade | Custo | Segurança | Melhor uso
-- | -- | -- | -- | --
On-Chain | ~10 min | Variável | Máxima (PoW) | Guardar valor
Lightning | < 1s | < $0,01 | Alta | Pagamentos diários
Liquid | 1 min | ~R$ 0,05 | Média (federação) | Uso diário + privacidade
Spark | Instantâneo | Gratuito | Média (1-de-n) | Stablecoins nativas
Ark | Instantâneo | Quase zero | Média (VTXO expira) | Onboarding sem canais

#### Regra de Ouro
> "Camada base guarda. Segunda camada move>"

- **Valor parado por muito tempo** → Bitcoin on-chain (cofre)
- **Valor em movimento frequente** → Lightning, Liquid, Spark ou Ark (ponte)

Ninguém carrega a poupança inteira no bolso, nem vai ao mercado com o cofre. A pilha do Bitcoin funciona igual.