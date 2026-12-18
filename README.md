# Skyviewer

Interface web de inteligência geoespacial e monitoramento urbano: mapa interativo com camadas temáticas (segurança pública, iluminação, alagamento, focos de dengue), filtros por cidade/período/turno, mapa de calor, grade de concentração espacial, filtros de câmeras e modelos 3D sobre o mapa.

**Demo:** https://matheuscarvalhofarias.github.io/skyviewer/

![Skyviewer — acesso à plataforma](docs/screenshot.png)

## Stack

- HTML, CSS e JavaScript puro (módulos por domínio: `layers.js`, `security.js`, `models3d.js`, `camerafilters.js`, `imagery.js`, `social.js`)
- [Mapbox GL JS](https://docs.mapbox.com/mapbox-gl-js/) para o mapa base e as camadas
- [Three.js](https://threejs.org/) (vendorizado em `vendor/three/`) para os modelos 3D
- Sem etapa de build: é um site estático

## Como rodar

Sirva a pasta com qualquer servidor estático e abra no navegador:

```bash
npx serve .
# ou
python -m http.server 8000
```

Depois acesse `http://localhost:8000` (ou a porta indicada).

## Camadas e dados

O módulo de camadas territoriais está documentado em [CAMADAS.md](CAMADAS.md), incluindo categorias, filtros, visualizações (mapa de calor e grade de ~1 km) e as fontes de dados de referência (GeoSampa, Ministério da Saúde e SSP-SP).

## Testes

A lógica de agregação espacial das camadas tem teste automatizado:

```bash
node --test layers.test.cjs
```

## Estrutura

```
index.html          # página principal
theme.css           # tema e layout
layers.js/.css      # camadas territoriais e análise espacial
security.js/.css    # módulo de segurança pública
models3d.js/.css    # modelos 3D sobre o mapa
camerafilters.js    # filtros e formulário de câmeras
imagery.js/.css     # imagens aéreas/satélite
social.js/.css      # indicadores sociais
assets/             # modelos, imagens e ícones
vendor/             # Three.js e meshoptimizer
```
