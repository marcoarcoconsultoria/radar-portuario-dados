# Regras de atualização

## Ocorrências (`data/ocorrencias.json`)
- Só entram casos de 2024 em diante, verificados na própria página da notícia.
- Campos: `id`, `ano`, `data` (AAAA-MM-DD, data do fato), `local`, `uf`, `regiao`, `polo`, `x`, `y`, `lat`, `lon`, `categoria`, `resumo`, `kg`, `local_aproximado`, `fonte`, `url`, `ambito`.
- `id` novo continua a sequência do ano (`OC-26NN`). Nunca renumerar ids antigos.
- `categoria`: Apreensão de drogas, Pirataria fluvial, Roubo de carga, Invasão de terminal, Desvio de conduta, Operação policial, Contrabando e descaminho.
- `Contrabando e descaminho`: retenção ou apreensão pela Receita Federal (ou fisco estadual) de mercadoria falsificada, irregular ou sem documentação fiscal em porto, terminal, porto seco ou embarcação (perfumes, roupas, cigarros eletrônicos, brinquedos, combustível etc.). Droga continua em Apreensão de drogas; ação da PF ou da polícia contra grupos criminosos continua em Operação policial.
- `ambito`: Porto ou terminal (dentro da instalação, no cais ou no fundeio), Embarcação ou hidrovia (em navegação, em bases fluviais ou em comunidades ribeirinhas), Fora do porto (galpão, imóvel, rodovia ou transportadora ligados à rota portuária). Na dúvida, conferir o local exato na fonte oficial.
- `regiao`: Norte, Nordeste, Centro-Oeste, Sudeste, Sul.
- Um registro por fato. Operação que desdobra um fato anterior entra como registro novo.
- Local: usar o município informado na fonte; se a fonte não informar, buscar outra reportagem do mesmo fato antes de aproximar.
- `kg` só quando a notícia der um número; senão `null`.
- Sem travessões (—) nos textos.
- Polo já existente: reutilizar `x`, `y`, `lat`, `lon` do polo. Polo novo: calcular `x`, `y` assim:

```python
from pyproj import Transformer
tr = Transformer.from_crs('EPSG:4326', '+proj=poly +lat_0=0 +lon_0=-54 +x_0=5000000 +y_0=10000000 +ellps=aust_SA +towgs84=-57,1,-41,0,0,0,0 +units=m +no_defs', always_xy=True)
X, Y = tr.transform(lon, lat)
k = 0.000161701268187 * 15.5 * 0.09216589861751152
x = round((X - 2791531.40873) * k, 1); y = round(-(Y - 10585904.489) * k, 1)
# conferência: Santos (-46.31, -23.96) -> x 690.9, y 752.6
```

## Resumos (`data/resumos.json`)
- Atualização DIÁRIA, logo após a meia-noite (Manaus). A edição cobre a semana de segunda a domingo e é atualizada todo dia.
- Mais nova primeiro em `resumos`. A edição de uma semana nova (segunda a domingo) só é criada quando aparecer a PRIMEIRA notícia daquela semana. Enquanto a semana nova não tiver nenhuma notícia, não criar edição vazia: a edição anterior continua sendo a primeira da lista (a "Atual" do site).
- Campos: `edicao` (número sequencial), `id` (data da segunda-feira), `inicio`, `fim`, `publicado_em` (data da última verificação, atualizada todo dia), `titulo`, `destaques` (2 a 4 frases), `noticias` (mais nova primeiro: `data`, `titulo`, `local`, `categoria`, `fonte`, `url`, `ocorrencia_id`), `numeros` (`ocorrencias`, `kg`).
- Texto impessoal, sem primeira pessoa, sem travessões.
- Dia sem novidade: só atualizar `publicado_em` e `atualizado_em`. Nunca publicar edição sem notícia.

Ao final, atualizar `atualizado_em` nos dois arquivos.
