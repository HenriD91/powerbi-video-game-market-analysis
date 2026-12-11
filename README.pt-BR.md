[🇺🇸 English](README.md) | 🇧🇷 Português

# Análise do Mercado de Videogames (1980-2010) | Power BI

## Sobre o projeto

Projeto desenvolvido em quatro etapas durante uma mentoria com [Gabriel Lima Gomes](https://www.linkedin.com/in/gabriellimagomes). A partir de dados de vendas compilados pelo VGChartz e obtidos no Kaggle, realizei o **tratamento dos dados** e uma **análise exploratória** do mercado global de jogos, indo além dos números: verificar crenças populares, identificar padrões e interpretar os achados com contexto histórico.

**Resultado em uma linha:** O mercado é concentrado em poucos grandes sucessos e tem preferências regionais bem distintas, mas a base só representa a indústria com confiabilidade até o início dos anos 2010, porque cobre apenas vendas físicas.

📄 [Leia o artigo completo no LinkedIn](https://www.linkedin.com/pulse/como-o-mercado-de-games-evoluiu-1980-2010-e-que-poderia-delgado-jo1pe/)

## Dashboards

### 1. Validação da base

![Série temporal de vendas e de jogos distintos](images/pt-br/02_Serie_Temporal.png)

Antes de interpretar qualquer resultado, testa se a base cobre o mercado em todo o período. A queda dos registros a partir de 2010 revela um limite da fonte, e não uma retração da indústria.

### 2. Diferenças regionais

![Vendas por geração de consoles e região](images/pt-br/03_Geracoes.png)

![Distribuição regional de vendas por empresa](images/pt-br/06_Distribuicao_de_Empresas.png)

![Distribuição regional de vendas por gênero](images/pt-br/07_Distribuicao_de_Generos.png)

Compara plataformas, empresas e gêneros entre as regiões. O Japão se diferencia dos mercados ocidentais pela preferência por portáteis, por empresas locais e por outros gêneros de jogo.

### 3. Concentração de mercado

![Outliers de vendas por plataforma](images/pt-br/04_Outliers.png)

![Contagem de jogos por plataforma](images/pt-br/05_Jogos_por_Plataforma.png)

Poucos sucessos puxam as vendas, o que dificulta a entrada de novos concorrentes. Os portáteis da Nintendo seguem o padrão inverso: muitos lançamentos que vendem pouco individualmente, mas somam um grande volume.

### 4. Fabricantes e publicadoras

![Vendas por fabricante de consoles](images/pt-br/01_Fabricantes.png)

![Vendas globais por empresa](images/pt-br/08_Vendas_por_Empresa.png)

Compara o desempenho das três fabricantes de consoles e das publicadoras. A ausência de vendas digitais na base limita a conclusão sobre quem domina o mercado.

## Ferramentas e técnicas

- **LibreOffice Calc e Excel:** Separação de colunas mescladas, conversão para .xlsx e padronização dos números das colunas de vendas.
- **Power Query:** Correção de tipos de dados e tratamento de registros ausentes ("N/A" e "Unknown") nas colunas de plataforma, ano e publicadora.
- **DAX:** Tabela calculada com a ordem cronológica das plataformas e medidas para a distribuição regional relativa de vendas.
- **Visualização:** Gráficos de linha, colunas, tabelas e boxplot (visual Box and Whisker, da MAQ Software).

## Dados

Dados de vendas de jogos compilados pelo [VGChartz](https://www.vgchartz.com/) e obtidos via [Kaggle](https://www.kaggle.com/datasets/gregorut/videogamesales) (conjunto publicado por gregorut), com vendas por região e globais, em milhões. Após o tratamento, a base passou de 16.599 para 16.191 linhas. Cobre apenas vendas físicas.

O conjunto de dados original não está incluído neste repositório, pois sua licença no Kaggle consta como "Desconhecida". Para reproduzir a análise, baixe-o diretamente no Kaggle.

## Autor do projeto

**Henrique Delgado do Amaral e Silva** | [LinkedIn](https://www.linkedin.com/in/henriquedelgadoamaral/) | [Email](mailto:henrique.delgado.amaral@tutanota.com)
