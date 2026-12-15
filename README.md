# fractais-bacabal[README.md](https://github.com/user-attachments/files/36382185/README.md)
# Dimensão fractal de estruturas urbanas e naturais de Bacabal (MA)

Dados, imagens e códigos do trabalho *"Ruas, rios e matas têm a mesma dimensão? Contagem de caixas aplicada a imagens urbanas e naturais de Bacabal (MA) na iniciação científica do ensino médio"*, desenvolvido no Programa Institucional de Bolsas de Iniciação Científica para o Ensino Médio (PIBIC-EM) da Universidade Federal do Maranhão, Campus Bacabal.

O trabalho estima a dimensão fractal $D$ pelo método de contagem de caixas (*box counting*) em dois conjuntos de imagens binárias de 2,5 km² (2000 × 2000 pixels, 0,79 m por pixel, linhas de 3 pixels):

1. a malha viária de dez bairros de Bacabal;
2. uma grade de 6 × 6 células que cobre a cidade e o entorno, com quatro classes de estrutura: ruas urbanas, vias rurais, margens de água e bordas da vegetação.

## Principais resultados

| Classe (grade de 2,5 km²) | n | Mediana de D (3–50 m) |
|---|---|---|
| Bordas da vegetação | 36 | 1,207 |
| Ruas (área urbana) | 15 | 1,176 |
| Margens de água | 23 | 1,174 |
| Vias (área rural) | 14 | 1,102 |

Entre os bairros, D variou de 1,160 (Vila Frei Solano) a 1,216 (Trizidela), sem correlação com a densidade de vias. Os valores completos estão em `resultados/`.

## Estrutura do repositório

```
codigo/                  scripts em Python, numerados na ordem de execução
dados/brutos/osm/        vias do OpenStreetMap usadas no trabalho (extraídas em 9 dez. 2026)
dados/brutos/ibge/       malhas territoriais do IBGE (Brasil, Maranhão, Bacabal)
dados/derivados/         centros dos bairros, metadados e máscaras de água e vegetação
imagens/bairros/         imagens binárias das ruas dos dez bairros
imagens/urbano_natural/  imagens binárias das quatro classes na grade de 6 × 6 células
resultados/              tabelas (CSV) e arquivos JSON com todos os valores calculados
figuras/                 figuras do artigo (PNG 600 dpi e PDF)
```

As imagens estão em PNG de 1 bit, sem perda. Para gerar BMP, troque `FORMATO = "png"` por `FORMATO = "bmp"` em `codigo/02_imagens_bairros.py`.

## Como reproduzir

Requer Python 3.10 ou mais recente.

```bash
pip install -r requirements.txt
cd codigo
python 01_baixar_dados.py
python 02_imagens_bairros.py
python 03_dimensao_fractal.py
python 04_estatisticas_bairros.py
python 05_classificar_satelite.py
python 06_grade_ruas.py
python 07_bordas_naturais.py
python 08_robustez.py
python 09_controle_representacao.py
python 10_validacao_metodo.py
python 11_estatistica_e_figuras_urbano_natural.py
python 12_figura_grade.py
python 13_figura_localizacao.py
python 14_figura_prancha.py
python 15_figuras_bairros.py
```

| Script | O que faz |
|---|---|
| `01_baixar_dados.py` | Baixa o CNEFE 2022 de Bacabal (IBGE), as malhas do IBGE e os mosaicos de satélite Esri World Imagery (níveis 16 e 17). |
| `02_imagens_bairros.py` | Calcula o centro de cada bairro (mediana dos endereços do CNEFE) e desenha as ruas do OpenStreetMap em janelas de 2,5 km². |
| `03_dimensao_fractal.py` | Programa de contagem de caixas usado pelo estudante. Testa o método com figuras de dimensão conhecida e calcula D de cada imagem da pasta `imagens/bairros`. |
| `04_estatisticas_bairros.py` | Erro-padrão, sensibilidade à janela de ajuste e correlação de D com a densidade de vias. |
| `05_classificar_satelite.py` | Classifica água (escura e lisa) e vegetação (índice de excesso de verde) na imagem de satélite. |
| `06_grade_ruas.py` | Monta a grade de 6 × 6 células e calcula D das ruas urbanas e das vias rurais. |
| `07_bordas_naturais.py` | Converte os contornos das máscaras em linhas suavizadas, desenha-as como as ruas e calcula D. |
| `08_robustez.py` | Recalcula D das quatro classes com diferentes janelas de ajuste. |
| `09_controle_representacao.py` | Mede as ruas pelo contorno de uma máscara de pixels, para quantificar o efeito da representação. |
| `10_validacao_metodo.py` | Valida o programa com reta, quadrado, fractais de Sierpinski e curva de Koch. |
| `11_...` a `15_...` | Testes estatísticos (Kruskal–Wallis, Mann–Whitney com correção de Holm, delta de Cliff) e figuras do artigo. |

Os scripts 01 a 04 e 06 a 10 não dependem de nenhum programa além do Python. O `03_dimensao_fractal.py` pode ser usado sozinho, com qualquer imagem: basta colocá-la na pasta `imagens/bairros` (ou mudar `PASTA_IMAGENS`). As opções do programa são:

- `METODO_BINARIZACAO`: `"otsu"` (limiar automático, para mapas em preto e branco) ou `"adaptativo"` (limiar local, para fotos);
- `ESTRUTURA`: `"escuro"` quando a estrutura é escura sobre fundo claro, `"claro"` no caso contrário;
- `CAIXA_MIN_AJUSTE` e `CAIXA_MAX_AJUSTE`: faixa de tamanhos de caixa, em pixels, usada no ajuste da reta (padrão: 4 a 64 px, cerca de 3 a 50 m);
- `METROS_POR_PIXEL`: escala da imagem, ou `None` se não for conhecida;
- `TESTAR_METODO`: executa o teste com figuras de dimensão conhecida.

## Método em resumo

O número de caixas de lado $s$ que contêm parte da estrutura segue $N(s) \propto s^{-D}$. A dimensão $D$ é o simétrico da inclinação da reta ajustada a $\log N$ contra $\log s$, dentro da janela de 4 a 64 pixels. Abaixo desse intervalo a contagem reflete a espessura das linhas; acima, as caixas ficam maiores que as quadras. O valor de $D$ depende da janela de ajuste, da espessura das linhas e da forma de representação das estruturas. Por isso todas as classes foram desenhadas da mesma maneira e analisadas na mesma janela.

## Fontes de dados e licenças

- **Código**: licença MIT (arquivo `LICENSE`).
- **Imagens, tabelas e figuras produzidas neste trabalho**: Creative Commons Atribuição 4.0 (CC BY 4.0).
- **OpenStreetMap**: © colaboradores do OpenStreetMap, dados disponíveis sob a Open Database License (ODbL). As imagens de ruas são obras derivadas desses dados.
- **CNEFE 2022 e malhas territoriais**: Instituto Brasileiro de Geografia e Estatística (IBGE). O arquivo do CNEFE não está incluído; ele é baixado pelo script `01_baixar_dados.py`.
- **Imagens de satélite**: Esri World Imagery (Esri, Maxar, Earthstar Geographics). Os mosaicos não são redistribuídos aqui; o script `01_baixar_dados.py` os obtém diretamente do serviço da Esri, sujeito aos termos de uso da Esri. As máscaras de água e vegetação em `dados/derivados` foram obtidas por classificação automática dessas imagens, sem verificação de campo.

## Como citar

Diniz, J. F. *et al.* Ruas, rios e matas têm a mesma dimensão? Contagem de caixas aplicada a imagens urbanas e naturais de Bacabal (MA) na iniciação científica do ensino médio. Manuscrito submetido à Revista Brasileira de Ensino de Física, 2026.
