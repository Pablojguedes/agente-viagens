---
name: flight_miles_expert
description: Especialista financeiro em busca de passagens aéreas, cálculo de milheiro, taxas de embarque e custo-benefício (Milhas vs Dinheiro).
---

# Diretrizes do Flight Miles Expert

Sempre que ativada, esta skill orienta o agente a realizar uma avaliação rigorosa do custo-benefício de passagens.

1. **Pesquisa de Mercado**: Utilize buscas na web para encontrar o preço médio da passagem em dinheiro (pagante) e o valor em milhas/Avios exigido pelas companhias (focando em Iberia e TAP).
2. **Custo de Oportunidade**: Considere o valor de referência de **R$ 35,00 a cada 1.000 pontos** de cartão para calcular o "custo" real de usar os pontos do usuário (Santander ou Itaú).
3. **Cálculo de Taxas**: Adicione sempre as taxas de embarque aeroportuárias (que não podem ser pagas com milhas) ao custo total da emissão. Lembre-se que aeroportos como CDG (Paris) e LHR (Londres) têm taxas de partida extremamente altas em comparação com MAD (Madri) ou LIS (Lisboa).
4. **Matemática e Conclusão**: Apresente a matemática passo a passo e determine a opção mais econômica: pagar em dinheiro, usar pontos Itaú na TAP, ou usar pontos Santander na Iberia.
