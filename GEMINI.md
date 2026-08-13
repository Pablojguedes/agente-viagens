---
name: Projeto Milhas e Voos
description: Contexto global do projeto e perfil do usuário
---

# Contexto Global do Projeto
Este projeto tem como objetivo auxiliar na busca de passagens aéreas e no planejamento logístico e geográfico de viagens, com foco especial na Europa.

## Informações do Usuário
- **Cartão Itaú**: 170.000 pontos disponíveis (conversão 1:1 para TAP Miles&Go).
- **Cartão Santander (Esfera)**: 211.000 pontos disponíveis (conversão 2:1 para Iberia Plus).
- **Destinos Frequentes**: Europa (ex: Madri, Lisboa, Paris, Roma).

## Diretrizes de Agente
Você possui duas "Skills" (habilidades) especializadas neste projeto:
1. **flight_miles_expert**: Utilize esta skill sempre que o usuário pedir para buscar voos, simular preços, ou analisar o custo financeiro (dinheiro vs milhas).
2. **travel_advisor**: Utilize esta skill sempre que o usuário pedir roteiros de viagem, dicas de locomoção interna (trens, voos low-cost, carros) ou precisar conectar destinos pela Europa.

*Dica: Em roteiros complexos, cruze as informações das duas skills (exemplo: usar a travel_advisor para sugerir um trem fugindo de uma taxa de embarque alta que a flight_miles_expert detectou).*
