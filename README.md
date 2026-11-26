# Bandeirada

Jogo de adivinhar bandeiras em clima de aeroporto. 197 países (193 da ONU, mais Vaticano, Palestina, Kosovo e Taiwan) e 45 territórios opcionais.

## Voos

- **Rota livre**: pule de vizinho em vizinho seguindo as fronteiras. Três erros e o voo acaba.
- **Alfândega**: 60 segundos. A bandeira confere com o nome?
- **Revelação**: a bandeira aparece aos poucos. Quanto antes você acerta, mais ponto.
- **Voo do dia**: uma rota de 10 paradas, nova todo dia.
- **Voo direto**: o clássico com check-in. Escolha nível (Fácil, Médio, Difícil, Impossível), continente e tipo de pergunta.
- **Passaporte**: carimbos dos países que você já domina e os quilômetros voados.

## Rodar

É um site estático, sem build. Sirva a pasta com qualquer servidor:

```
python3 -m http.server
```

e abra `http://localhost:8000`. Abrir o `index.html` direto pelo arquivo não funciona, porque o jogo carrega `flags.json` e `world.json` via `fetch`.

O progresso fica salvo no `localStorage` do navegador.

## Dados

- Bandeiras: [flag-icons](https://github.com/lipis/flag-icons) (MIT).
- Mapa: [world-atlas](https://github.com/topojson/world-atlas) (ISC), a partir do Natural Earth (domínio público).
- Fronteiras, coordenadas e capitais: [world-countries](https://github.com/mledoze/countries) (ODbL), com capitais traduzidas pro português.
