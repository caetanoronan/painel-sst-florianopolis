# Temperatura da Superficie do Mar (SST) - Florianopolis

Dashboard interativo da Temperatura da Superficie do Mar (SST) em 11 pontos de amostragem no entorno de Florianopolis, Santa Catarina.

O produto foi preparado para consulta, apresentacao, qualificacao academica e futura publicacao em GitHub Pages. Ele permite observar a serie temporal mensal, tendencia anual, sazonalidade, cobertura dos dados e comparacao entre locais.

## Acesso

Para abrir localmente, use:

```text
index.html
```

Ou acesse diretamente:

```text
dashboard/painel_sst_florianopolis_plotly.html
```

Webmap independente:

```text
webmap/webmap_sst_florianopolis.html
```

Depois de publicar no GitHub Pages, o arquivo `index.html` sera a porta de entrada do repositorio, com acesso ao dashboard completo e ao webmap. O link publico podera ser adicionado depois na apresentacao.

## O Que Foi Gerado

O repositorio contem um painel interativo em HTML com graficos Plotly e mapa interativo. O dashboard foi construido a partir da base otimizada de SST e organiza os resultados por local de amostragem.

O painel inclui:

- Index explicativo com acesso ao dashboard completo e ao webmap.
- Modo escuro no index, no dashboard e no webmap.
- Lista nominal dos 11 pontos analisados na pagina inicial.
- Aba de introducao com descricao do produto.
- Aba de metodologia com as estatisticas utilizadas.
- Aba de glossario com termos tecnicos do painel.
- Mapa dos 11 pontos de amostragem.
- Webmap separado para consulta externa dos pontos.
- Serie mensal por local, com filtro de inicio e fim.
- Media movel de 12 meses.
- Media anual e tendencia exploratoria por local.
- Sazonalidade mensal calculada para o periodo completo.
- Comparacao de sazonalidade entre ate quatro locais.
- Cobertura anual dos registros validos.
- Comparacao geral entre os pontos.
- Exportacao nativa dos graficos em PNG pela barra do Plotly.

## Como Ler Cada Resultado

### Mapa Dos Pontos

O mapa mostra a localizacao dos 11 pontos de amostragem. A cor dos pontos representa a SST media de cada local: cores mais frias indicam medias menores e cores mais quentes indicam medias maiores. O ponto selecionado aparece destacado para facilitar a leitura espacial.

A aba Mapa do dashboard tambem possui um botao para abrir o webmap independente em uma nova pagina.

Os mapas possuem limite de zoom minimo e maximo para evitar afastamento excessivo da area de estudo ou aproximacao exagerada dos pontos.

### Serie Mensal Por Local

A serie mensal mostra a media mensal da SST no local selecionado. O eixo temporal e continuo, permitindo observar a evolucao de 2002 a 2025. As cores separam os anos e a media movel de 12 meses ajuda a visualizar variacoes mais persistentes.

### Tendencia Anual Por Local

O grafico anual resume cada ano em uma media de SST. A linha tracejada representa uma tendencia linear exploratoria em graus Celsius por decada. Essa tendencia deve ser interpretada junto com a cobertura anual e com as lacunas dos dados.

### Sazonalidade Por Local

A sazonalidade mostra o ciclo medio mensal da SST no periodo completo. Ela ajuda a identificar meses mais quentes, meses mais frios e a amplitude sazonal. A comparacao permite colocar ate quatro locais no mesmo grafico.

### Cobertura Por Local

A cobertura anual mostra a proporcao de registros validos em cada ano. Anos com cobertura baixa devem ser interpretados com mais cautela, pois a media anual pode estar apoiada em menos observacoes validas.

### Comparacao Entre Locais

A comparacao entre locais organiza os pontos em rankings de SST media e tendencia diaria estimada. Essa aba serve como leitura espacial exploratoria para identificar pontos mais quentes, mais frios ou com tendencia mais intensa.

### Webmap Independente

O webmap e uma pagina separada do dashboard completo. Ele foi pensado para consulta externa rapida dos pontos de amostragem, mantendo o mapa, seletor de local e indicadores espaciais principais em uma interface mais leve.

O webmap tambem possui modo escuro e os mesmos limites de zoom usados no mapa do dashboard.

## Glossario

### SST

Sigla de Sea Surface Temperature, ou Temperatura da Superficie do Mar. Representa a temperatura estimada na camada superficial do oceano.

### MODIS-Aqua

Sensor orbital a bordo do satelite Aqua, usado para observar propriedades da superficie terrestre e oceanica, incluindo produtos relacionados a temperatura da superficie do mar.

### L3SMI

Produto de nivel 3 em grade espacial padronizada. No painel, foi usado para extrair a banda SST nos pontos costeiros analisados.

### Banda SST

Camada do produto MODIS-Aqua que contem os valores de temperatura da superficie do mar usados como base para as estatisticas.

### Ponto De Amostragem

Coordenada geografica usada para representar um local costeiro. Cada ponto tem latitude, longitude, nome e serie temporal propria.

### Buffer Espacial

Area ao redor do ponto usada na extracao para reduzir ruido de pixel individual e representar melhor o entorno imediato do local.

### Raio De Amostragem

Distancia usada para criar o buffer ao redor de cada ponto. Neste produto, foi usado raio de 8 km para captar melhor a agua no entorno costeiro.

### Pixels Validos

Quantidade de pixels com valor de SST disponivel dentro do buffer em cada imagem. Ajuda a avaliar se a media foi calculada com boa disponibilidade espacial.

### Registro Valido

Observacao com valor numerico de SST disponivel apos a limpeza da base. Esses registros entram nas medias, tendencias e graficos.

### Valor Ausente

Registro sem SST valida. No arquivo, valores `-9999` foram interpretados como ausencia de dado e excluidos dos calculos de temperatura.

### Cobertura Valida

Percentual de registros que possuem SST valida em relacao ao total de registros. Ajuda a avaliar a consistencia da serie.

### Media Mensal

Valor medio da SST calculado para um mes especifico em um local. E a base da serie temporal mensal exibida no painel.

### Media Anual

Valor medio da SST calculado para cada ano em um local. Resume a variabilidade mensal em um indicador anual.

### Media Movel

Suavizacao da serie temporal. No painel, usa janela de 12 meses para destacar variacoes persistentes e reduzir oscilacoes de curto prazo.

### Sazonalidade

Padrao medio ao longo dos meses do ano. Mostra o ciclo tipico de aquecimento e resfriamento da SST durante o periodo completo.

### Media Climatologica Mensal

Media de todos os valores validos de um mesmo mes ao longo dos anos. Todos os janeiros formam janeiro, todos os fevereiros formam fevereiro, e assim por diante.

### Tendencia Exploratoria

Estimativa simples da direcao da serie no tempo. Indica aumento ou reducao media, mas deve ser interpretada com cautela metodologica.

### Regressao Linear Simples

Metodo estatistico que ajusta uma reta entre tempo e SST. A inclinacao dessa reta e usada como indicador de tendencia.

### Graus Celsius Por Decada

Unidade usada para expressar a tendencia. Mostra quanto a SST variaria, em media, ao longo de dez anos segundo a regressao.

### Valor-p

Indicador estatistico associado a regressao. Valores menores sugerem maior evidencia estatistica da tendencia, mas nao eliminam a necessidade de avaliar a qualidade da serie.

### R2

Medida de ajuste da regressao. Indica a proporcao da variacao explicada pela reta; em series ambientais, valores baixos sao comuns por causa da variabilidade natural.

### Amplitude Termica

Diferenca entre valores mais quentes e mais frios. Pode ser observada na sazonalidade, nas medias anuais e na faixa minima-maxima.

### Escala De Cores

Representacao visual dos valores de SST ou cobertura. No mapa e nos graficos, a cor ajuda a identificar rapidamente valores baixos, intermediarios e altos.

### GitHub Pages

Servico usado para publicar o painel como pagina web a partir de um repositorio GitHub, permitindo acesso por link publico.

### Plotly

Biblioteca usada para gerar os graficos interativos. Permite zoom, inspecao dos valores e exportacao das figuras em PNG.

### Google Earth Engine

Plataforma usada para acessar, processar e exportar dados geoespaciais e produtos de sensoriamento remoto em escala temporal ampla.

### reduceRegion

Funcao do Earth Engine usada para resumir pixels dentro de uma geometria. No script, calcula media de SST e contagem de pixels validos no buffer.

### bestEffort

Parametro do Earth Engine que permite ajustar o processamento quando a regiao ou escala tornam a operacao pesada, evitando falhas por limite computacional.

### Export.table.toDrive

Comando do Earth Engine usado para exportar a tabela final para o Google Drive em formato CSV.

## Dados

Arquivo principal:

```text
dados/sst_pontos_florianopolis_otimizado.csv
```

Resumo da base otimizada:

```text
Periodo: 2002-07-03 a 2025-11-30
Locais: 11
Registros totais: 92.807
Registros validos de SST: 42.301
Cobertura valida: 45,58%
```

Valores `-9999` foram tratados como ausencia de dado antes dos calculos estatisticos.

## Locais De Amostragem

- Armacao
- Caieira Barra Sul
- Canasvieiras
- Governador Celso Ramos
- Gravata
- Ponta das Canas
- Ponta do Coral
- Prainha B. Lagoa
- Ribeirao da Ilha
- Saco dos Limoes
- Saquinho

## Fonte Dos Dados

Os dados foram exportados do Google Earth Engine a partir da colecao:

```text
NASA/OCEANDATA/MODIS-Aqua/L3SMI
```

Banda utilizada:

```text
sst
```

## Script De Coleta No Google Earth Engine

A coleta foi feita no [Google Earth Engine Code Editor](https://code.earthengine.google.com/). O script abaixo define os 11 pontos de amostragem, filtra a colecao MODIS-Aqua L3SMI, aplica buffer de 8 km, calcula media de SST e contagem de pixels validos, e exporta uma tabela CSV para o Google Drive.

```javascript
var locais = ee.FeatureCollection([
  ee.Feature(ee.Geometry.Point([-48.537680, -27.571774]), {local: 'Ponta do Coral'}),
  ee.Feature(ee.Geometry.Point([-48.546458, -27.614336]), {local: 'Saco dos Limões'}),
  ee.Feature(ee.Geometry.Point([-48.573951, -27.768931]), {local: 'Ribeirão da Ilha'}),
  ee.Feature(ee.Geometry.Point([-48.564104, -27.817254]), {local: 'Caieira Barra Sul'}),
  ee.Feature(ee.Geometry.Point([-48.536162, -27.357178]), {local: 'Governador Celso Ramos'}),
  ee.Feature(ee.Geometry.Point([-48.475457, -27.427532]), {local: 'Canasvieiras'}),
  ee.Feature(ee.Geometry.Point([-48.436332, -27.393017]), {local: 'Ponta das Canas'}),
  ee.Feature(ee.Geometry.Point([-48.421099, -27.579987]), {local: 'Prainha B. Lagoa'}),
  ee.Feature(ee.Geometry.Point([-48.433162, -27.613328]), {local: 'Gravatá'}),
  ee.Feature(ee.Geometry.Point([-48.499229, -27.748066]), {local: 'Armação'}),
  ee.Feature(ee.Geometry.Point([-48.536523, -27.803289]), {local: 'Saquinho'})
]);

var dataInicio = '2002-01-01';
var dataFim = '2026-01-01';

var sstCollection = ee.ImageCollection('NASA/OCEANDATA/MODIS-Aqua/L3SMI')
  .filterDate(dataInicio, dataFim)
  .select('sst');

var raioAmostragem = 8000;
var semValor = -9999;

var extracaoTabela = sstCollection.map(function(image) {
  var data = image.date().format('yyyy-MM-dd', 'UTC');
  var imageId = image.get('system:index');

  return locais.map(function(ponto) {
    var geom = ponto.geometry();
    var coords = geom.coordinates();

    var stats = image.reduceRegion({
      reducer: ee.Reducer.mean()
        .combine({
          reducer2: ee.Reducer.count(),
          sharedInputs: true
        }),
      geometry: geom.buffer(raioAmostragem),
      scale: 4616,
      bestEffort: true,
      maxPixels: 1e6
    });

    var sst = stats.get('sst_mean');
    var nPixels = stats.get('sst_count');

    return ee.Feature(geom, {
      data: data,
      image_id: imageId,
      local: ponto.get('local'),
      lon: coords.get(0),
      lat: coords.get(1),
      sst: ee.Algorithms.If(sst, sst, semValor),
      pixels_validos: ee.Algorithms.If(nPixels, nPixels, 0)
    });
  });
}).flatten();

Export.table.toDrive({
  collection: extracaoTabela,
  description: 'SST_Florianopolis_2002_2026_otimizado',
  fileFormat: 'CSV',
  fileNamePrefix: 'sst_pontos_florianopolis_otimizado'
});

Map.centerObject(locais, 11);
Map.addLayer(locais, {color: 'red'}, 'Locais');
```

## Passo A Passo Da Metodologia

Esta secao documenta como a base `dados/sst_pontos_florianopolis_otimizado.csv` foi transformada nos cartoes, graficos, mapa e webmap. A intencao e facilitar a leitura do produto e permitir que outra pessoa confira ou refaca os calculos.

Arquivos principais para consulta:

- [Base otimizada em CSV](dados/sst_pontos_florianopolis_otimizado.csv)
- [Script Python de limpeza, estatistica e geracao do painel](scripts/gerar_dashboard_sst_florianopolis_plotly.py)
- [Dashboard interativo](dashboard/painel_sst_florianopolis_plotly.html)
- [Webmap externo](webmap/webmap_sst_florianopolis.html)
- [Repositorio no GitHub](https://github.com/caetanoronan/painel-sst-florianopolis)
- [Pagina publicada no GitHub Pages](https://caetanoronan.github.io/painel-sst-florianopolis/)

## Formulas Estatisticas Usadas

As formulas abaixo representam os calculos aplicados no script `scripts/gerar_dashboard_sst_florianopolis_plotly.py`. Em todos os casos, os calculos sao feitos separadamente para cada local de amostragem.

### Valor Valido De SST

O valor `-9999` foi tratado como ausencia de dado.

```text
SST valida = SST, se SST != -9999
SST ausente = NaN, se SST = -9999
```

Assim, os valores ausentes contam para avaliar cobertura, mas nao entram em medias, minimos, maximos ou regressoes.

### Cobertura Valida

```text
cobertura (%) = (n_validos / n_total) x 100
```

Onde:

- `n_validos` = numero de registros com SST valida.
- `n_total` = numero total de registros do local ou do ano.

### Media De SST

```text
media = soma(SST_i) / n
```

Onde:

- `SST_i` = cada valor valido de SST.
- `n` = numero de valores validos usados na media.

Essa formula e usada para a SST media geral, media mensal, media anual e media sazonal.

### SST Minima E Maxima

```text
SST minima = menor valor valido de SST
SST maxima = maior valor valido de SST
```

Valores ausentes nao entram nesse calculo.

### Serie Mensal

Para cada local e cada mes:

```text
SST_mensal(local, mes) = soma(SST valida no mes) / n_validos_do_mes
```

No script:

```text
valid_local.groupby("year_month")["sst"].mean()
```

### Media Movel De 12 Meses

Para suavizar a serie mensal:

```text
MM12_t = media(SST_mensal de t-5 ate t+6)
```

Configuracao aplicada:

```text
janela = 12 meses
minimo = 6 meses validos
posicao = centralizada
```

No script:

```text
rolling(12, min_periods=6, center=True).mean()
```

### Media Anual

Para cada local e cada ano:

```text
SST_anual(local, ano) = soma(SST valida no ano) / n_validos_do_ano
```

No script:

```text
valid_local.groupby("year")["sst"].mean()
```

### Regressao Linear Simples

As tendencias usam regressao linear simples:

```text
y = a + b x
```

Onde:

- `y` = SST.
- `x` = tempo.
- `a` = intercepto da reta.
- `b` = inclinacao da reta.

A inclinacao `b` e calculada por:

```text
b = soma((x_i - media_x) (y_i - media_y)) / soma((x_i - media_x)^2)
```

O intercepto e:

```text
a = media_y - b media_x
```

### Tendencia Anual Por Decada

Na tendencia anual, `x` e o ano e `y` e a SST media anual.

```text
tendencia_anual_decada = b x 10
```

Unidade:

```text
graus Celsius por decada
```

No script:

```text
linregress(annual["year"], annual["sst_media"])
tendencia_anual_decada = slope x 10
```

### Tendencia Diaria Por Decada

Na tendencia diaria, `x` e a data convertida para numero ordinal e `y` e cada SST valida.

```text
tendencia_diaria_decada = b x 3652,5
```

Onde:

- `3652,5` representa aproximadamente 10 anos em dias.

No script:

```text
linregress(daily["ordinal"], daily["sst"])
tendencia_diaria_decada = slope x 3652.5
```

### R2 Da Regressao

O `R2` mostra a fracao da variacao explicada pela reta.

```text
R2 = r^2
```

Onde:

- `r` = coeficiente de correlacao retornado pela regressao.

No script:

```text
R2 = rvalue^2
```

### Valor-p

O valor-p vem do teste estatistico associado a inclinacao da regressao.

```text
H0: b = 0
H1: b != 0
```

Leitura usada no painel:

- Valor-p menor sugere maior evidencia estatistica de tendencia diferente de zero.
- Valor-p maior indica que a tendencia estimada deve ser interpretada com mais cautela.

### Sazonalidade Climatologica Mensal

A sazonalidade nao e calculada ano a ano. Ela usa todos os anos validos do periodo completo.

Para cada local e cada mes do calendario:

```text
SST_sazonal(local, mes_calendario) =
media de todos os valores validos daquele mes entre 2002 e 2025
```

Exemplo:

```text
Janeiro = media de todos os janeiros validos
Fevereiro = media de todos os fevereiros validos
...
Dezembro = media de todos os dezembros validos
```

No script:

```text
valid_local.groupby("month")["sst"].mean()
```

### 1. Leitura Da Base

O script `scripts/gerar_dashboard_sst_florianopolis_plotly.py` le o arquivo CSV otimizado e interpreta a coluna `data` como data calendario.

Colunas principais usadas:

- `data`: data da observacao.
- `local`: nome do ponto de amostragem.
- `lat`: latitude do ponto.
- `lon`: longitude do ponto.
- `sst`: temperatura da superficie do mar.

### 2. Tratamento Dos Valores Ausentes

A coluna `sst` e convertida para valor numerico. Em seguida, os valores `-9999` sao substituidos por ausencia de dado.

Esses registros continuam contando para a cobertura, mas nao entram nas medias, minimos, maximos ou regressoes.

### 3. Separacao Por Local

Todas as estatisticas sao calculadas separadamente para cada ponto de amostragem.

Isso e importante porque evita misturar os 11 pontos em uma unica media mensal. Assim, quando o usuario escolhe um local no filtro, os cartoes e graficos mostram somente os resultados daquele ponto.

### 4. Estatisticas Dos Cartoes-Resumo

Para o local selecionado, o painel calcula:

- Total de registros.
- Numero de registros validos.
- Numero de registros ausentes.
- Cobertura valida.
- SST media.
- SST minima.
- SST maxima.
- Tendencia diaria por decada.
- Tendencia anual por decada.
- Valor-p e R2 das regressoes.

Formula da cobertura:

```text
cobertura (%) = registros validos / registros totais x 100
```

Esses indicadores sao organizados por local e alimentam os cartoes do topo, a selecao do mapa, os textos de interpretacao e as abas de comparacao.

### 5. Serie Mensal

A serie mensal e calculada por local e por mes. Para cada mes, o painel usa a media dos registros validos de SST daquele ponto.

Formula:

```text
SST mensal = media dos valores validos de SST no mes
```

O grafico usa eixo temporal continuo. Assim, os anos aparecem em sequencia, sem sobrepor janeiro com janeiro, fevereiro com fevereiro etc.

No script, a coluna `year_month` coloca cada observacao no mes correspondente. Depois, os registros validos sao agrupados por `local` e `year_month`, mantendo uma serie mensal independente para cada ponto.

### 6. Media Movel De 12 Meses

A media movel de 12 meses e calculada sobre a serie mensal. Ela suaviza oscilacoes de curto prazo e ajuda a observar variacoes persistentes.

Configuracao usada:

```text
janela = 12 meses
minimo = 6 meses validos
posicao = centralizada
```

### 7. Media Anual

A media anual e calculada por local e por ano, usando somente registros validos.

Tambem sao calculados:

- SST media anual.
- SST minima anual.
- SST maxima anual.
- Numero de observacoes validas no ano.

Essa tabela anual alimenta o grafico "Tendencia anual por local" e tambem serve de base para a regressao anual exploratoria.

### 8. Tendencia Anual Exploratoria

A tendencia anual usa regressao linear simples entre o ano e a media anual de SST.

O resultado e convertido para graus Celsius por decada:

```text
tendencia anual = inclinacao da regressao x 10
```

Saidas apresentadas:

- Coeficiente angular convertido para graus Celsius por decada.
- Valor-p da regressao.
- R2, que indica a fracao da variacao explicada pela reta.

Essa tendencia e exploratoria. Ela ajuda a visualizar direcao e intensidade aproximada da variacao, mas nao substitui uma analise climatica completa.

### 9. Tendencia Diaria Exploratoria

A tendencia diaria usa todos os registros diarios validos do local. A data e convertida para numero ordinal e a regressao linear e aplicada entre data e SST.

Conversao para decada:

```text
tendencia diaria = inclinacao da regressao x 3652,5 dias
```

Essa tendencia usa mais observacoes que a anual, mas tambem fica mais sensivel a lacunas, sazonalidade e dependencia temporal entre registros proximos.

### 10. Sazonalidade

A sazonalidade e calculada como media climatologica mensal do periodo completo.

Isso significa:

- Todos os janeiros validos entram na media de janeiro.
- Todos os fevereiros validos entram na media de fevereiro.
- O mesmo procedimento e repetido ate dezembro.

Formula:

```text
SST sazonal de um mes = media de todos os valores validos daquele mes no periodo completo
```

A aba de sazonalidade permite comparar o local selecionado com ate tres outros pontos, totalizando ate quatro locais no mesmo grafico.

### 11. Cobertura Anual

A cobertura anual mede a proporcao de registros validos em cada ano.

Ela e usada para avaliar a disponibilidade dos dados e identificar anos com maior ausencia de observacoes, possivelmente associadas a nuvens, mascaras, falhas ou limitacoes de extracao.

Formula:

```text
cobertura anual (%) = registros validos do ano / registros totais do ano x 100
```

### 12. Comparacao Entre Locais

A comparacao entre locais reune indicadores gerais dos 11 pontos:

- SST media por local.
- Cobertura valida por local.
- Registros validos por local.
- Tendencia diaria por decada.

Essa aba serve para leitura espacial exploratoria e ajuda a observar diferencas entre pontos mais abrigados, expostos, ao norte, centro e sul da ilha.

### 13. Como O Script Entrega Os Resultados

Depois dos calculos, o script monta um objeto unico de dados para o painel:

- `monthly`: serie mensal e media movel de 12 meses por local.
- `annual`: medias anuais, minimos, maximos e contagem de observacoes por local.
- `seasonal`: media climatologica de janeiro a dezembro por local.
- `coverage`: total, validos, ausentes e percentual de cobertura por ano.
- `summary`: indicadores gerais usados nos cartoes do topo.
- `points`: coordenadas, SST media e estatisticas usadas no mapa.

Essas tabelas sao embutidas no HTML final como dados estruturados. Por isso, o dashboard e o webmap podem ser abertos diretamente pelo navegador, sem servidor local e sem banco de dados.

### 14. Reproducao Da Analise Estatistica

Para refazer o produto:

1. Confira se a base esta em `dados/sst_pontos_florianopolis_otimizado.csv`.
2. Instale as dependencias `pandas`, `numpy` e `scipy`.
3. Execute `python scripts/gerar_dashboard_sst_florianopolis_plotly.py`.
4. Abra `dashboard/painel_sst_florianopolis_plotly.html` para verificar o painel.
5. Abra `webmap/webmap_sst_florianopolis.html` para verificar o mapa independente.
6. Publique a pasta no GitHub Pages para compartilhar por link.

## Como Interpretar Com Cuidado

As tendencias apresentadas sao exploratorias. Para uma conclusao climatica mais robusta, recomenda-se complementar a analise com:

- Testes de autocorrelacao temporal.
- Avaliacao da sazonalidade.
- Analise das lacunas e da cobertura dos dados.
- Comparacao com outras bases oceanograficas.
- Consideracao de incertezas do sensor e do processamento.
- Contexto oceanografico local, como circulacao, profundidade, exposicao e influencia costeira.

## Estrutura Do Repositorio

```text
.
+-- index.html
+-- README.md
+-- A multi-scale high-resolution analysis of global sea surface temperature.pdf
+-- assets/
|   +-- marine-sst-cover.png
+-- dashboard/
|   +-- painel_sst_florianopolis_plotly.html
+-- webmap/
|   +-- webmap_sst_florianopolis.html
+-- dados/
|   +-- sst_pontos_florianopolis_otimizado.csv
+-- scripts/
    +-- gerar_dashboard_sst_florianopolis_plotly.py
```

## Como Regerar O Dashboard

Instale as dependencias:

```bash
pip install pandas numpy scipy
```

Execute dentro da pasta do repositorio:

```bash
python scripts/gerar_dashboard_sst_florianopolis_plotly.py
```

O arquivo sera recriado em:

```text
dashboard/painel_sst_florianopolis_plotly.html
webmap/webmap_sst_florianopolis.html
```

## Publicacao No GitHub Pages

Quando este material for enviado para um repositorio proprio no GitHub:

1. Enviar a pasta completa deste produto para o novo repositorio.
2. Confirmar que `index.html` esta na raiz.
3. Ativar o GitHub Pages nas configuracoes do repositorio.
4. Escolher a branch principal e a pasta raiz como fonte.
5. Copiar o link publicado.
6. Inserir esse link na apresentacao ou na qualificacao.

## Autoria E Referencias

**Autoria:** Caetano Ronan - UFSC, Pos-Graduacao em Oceanografia.

**Produto:** painel interativo de apoio a Qualificacao 1 do projeto sobre macrofitas marinhas das ilhas costeiras de Santa Catarina.

**Dados e ferramentas:** Google Earth Engine; NASA OceanColor / MODIS-Aqua L3SMI, banda SST; serie consolidada para 11 pontos costeiros de Florianopolis; scripts locais de organizacao, agregacao mensal/anual e regressao linear simples.

**Repositorio:** [github.com/caetanoronan/painel-sst-florianopolis](https://github.com/caetanoronan/painel-sst-florianopolis)

**Referencias de apoio:** documentacao do Google Earth Engine; documentacao do produto MODIS-Aqua L3SMI; Chin, T. M., Vazquez-Cuervo, J., & Armstrong, E. M. (2017). A multi-scale high-resolution analysis of global sea surface temperature. *Remote Sensing of Environment*. https://doi.org/10.1016/j.rse.2017.07.029; projeto "Macrofitas marinhas da Ilhas Costeiras de Santa Catarina".

## Exportacao Dos Graficos

Os graficos sao feitos em Plotly. Para baixar uma imagem:

1. Abra a aba do grafico desejado.
2. Passe o mouse sobre o grafico.
3. Clique no botao de camera da barra do Plotly.
4. Salve o PNG para usar em apresentacoes, relatorios ou documentos.

