# Toldo — site da agência

Site de uma página da Toldo, com três exemplos de sites para clientes (restaurante, alojamento local e cabeleireiro), um painel de gestão de demonstração e uma vista 3D com fotos 360° reais.

## Ver localmente

Abra a pasta com um servidor local (as texturas 3D não carregam com `file://`):

```
python3 -m http.server 8000
```

Depois vá a http://localhost:8000.

## Alterar contactos e preços

Tudo o que muda com frequência está no bloco `ALTERAR AQUI`, no início do `<script>` de `index.html`: número de WhatsApp, email, pacotes e manutenção.

## Estrutura

- `index.html` — o site inteiro (HTML, CSS e JS)
- `assets/m/` — fotos dos exemplos
- `assets/*-360.jpg` e `assets/cake/` — fotos 360° e bolo digitalizado da vista 3D
- `lib/` — three.js r128 (licença MIT)

## Créditos

- Fotos dos exemplos: [Pexels](https://www.pexels.com/license/) (uso livre).
- Fotos 360° e modelo 3D do bolo: [Poly Haven](https://polyhaven.com/license) (CC0).
- three.js: MIT.
