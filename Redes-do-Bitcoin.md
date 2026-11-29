# Bitcoin On-Chain
A rede principal (Layer 1). Segura, descentralizada e imutável, mas lenta (~10 min por bloco) e com taxas variáveis. <br>
**Melhor para**: guardar valor a longo prazo. É o "ouro digital".

# Bitcoin Lightning
Layer 2 com canais de pagamento entre usuários. Transações em menos de 1 segundo, custo de frações de centavo. Exige abrir canais e manter liquidez. <br>
**Melhor para**: pagamentos do dia a dia e micropagamentos.

# Bitcoin Liquid
Blockchain paralela conectada ao Bitcoin por two-way peg. Blocos de 1 minuto, taxa fixa de ~R$ 0,05, transações confidenciais (ninguém vê valores) e múltiplos ativos (L-BTC, DePix, USDT) na mesma carteira. Operada por federação de 15+ empresas. <br>
**Melhor para**: uso diário, comércio e privacidade.

# Bitcoin Spark
Layer 2 da Lightspark que usa statechains e criptografia FROST. Transferências instantâneas e sem taxa dentro da rede. Suporta USDT e USDB nativamente. Risco limitado ao momento da transferência (modelo 1-de-n). <br>
**Melhor para**: stablecoins e pagamentos instantâneos sem canais.

# Bitcoin Ark
Layer 2 onde múltiplos usuários compartilham um UTXO coletivo (VTXOs). Sem canais, sem liquidez prévia, sem nó online. <br>
**Atenção**: os VTXOs expiram — se não renovar, pode perder o saldo. <br>
**Melhor para**: onboarding fácil e pagamentos rápidos, não para guardar valor.

#  Tabela Comparativa
Rede | Velocidade | Custo | Segurança | Para quê?
-- | -- | -- | -- | --
On-Chain | ~10 min | Variável | Máxima (PoW) | Guardar valor
Lightning | < 1 seg | Centavos | Alta | Pagamentos diários
Liquid | 1 min | ~R$ 0,05 | Média (federação) | Uso diário + privacidade
Spark | Instantâneo | Grátis (dentro) | Média (1-de-n) | Stablecoins nativas
Ark | Instantâneo | Quase zero | Média (VTXO expira) | Onboarding fácil

> "Camada base guarda. Segunda camada move."
- **Valor parado por muito tempo** → fique no Bitcoin on-chain (cofre)
- **Valor que vai circular rápido** → suba para Lightning, Liquid, Spark ou Ark (ponte)
Ninguém carrega a poupança inteira no bolso, nem vai ao mercado com o cofre nas costas.