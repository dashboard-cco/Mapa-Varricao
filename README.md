# Mapa da varrição manual

Mapa interativo dos 650 circuitos de varrição manual (polígonos e sarjeta), com busca por VM, rota sugerida para os varredores e fundo do OpenStreetMap ou satélite.

- Abrir: https://dashboard-cco.github.io/Mapa-Varricao/
- Abrir num VM: acrescente `#vm` e o número, por exemplo `#vm338`.
- Abrir numa rota: `#r` e o código do circuito, por exemplo `#r131001`.
- Abrir num circuito: `#c` e o código, por exemplo `#c136501`.

Dados:
- `dados.js`: polígonos e sarjeta (Poligono_Geral e Sargeta_Geral, pasta Argos, 17/12/2026).
- `escala.js`: circuito de cada VM por dia, escala 5x2 nova (distribuição de 22/12/2026). Sem nomes nem matrículas.
- `rotas.js`: ordem sugerida para percorrer cada circuito, do ponto de início ao de fim (calculada em 29/12/2026).
