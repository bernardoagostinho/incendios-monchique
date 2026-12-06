# Guia do projeto: exposição a incêndios rurais em Monchique

Este guia leva-te do zero até um projeto publicado, numa etapa de cada vez. Cada etapa tem um notebook próprio, com exercícios para resolveres tu. Os notebooks não trazem o código feito: trazem a explicação, pistas e um ponto de controlo para saberes se acertaste.

**Como trabalhar**

- Faz uma etapa de cada vez e não saltes nenhuma.
- Quando ficares preso mais de 20–30 minutos, lê a documentação indicada, pesquisa o erro e, se continuar, pergunta-me. Mostra-me o código e o erro.
- No fim de cada etapa, faz um commit no Git com uma mensagem clara (por exemplo, `etapa 1: limites de Monchique`).
- Escreve à mão, num caderno ou num ficheiro `notas.md`, o que aprendeste em cada etapa. Isto ajuda muito a fixar.

---

## Etapa 0 — Preparar o ambiente (2–3 horas, com calma)

**Objetivo:** no fim desta etapa tens (1) o Python com todas as bibliotecas num ambiente próprio, (2) o Jupyter a abrir os notebooks do projeto e (3) esta pasta publicada no teu GitHub.

**Antes de começar:** os passos abaixo assumem **Windows**. Se usas Mac ou Linux, onde se fala da "Miniforge Prompt" usa o Terminal; os comandos são os mesmos.

Faz os passos por ordem e só avances quando o **✔ Verifica** de cada passo der o resultado esperado.

---

### Passo 0.1 — Pôr a pasta do projeto num sítio seguro

1. Descompacta a pasta `incendios-monchique` para um caminho **curto, sem espaços nem acentos e fora do OneDrive**. Por exemplo:
   `C:\Users\<o-teu-nome>\projetos\incendios-monchique`
2. Porquê? O OneDrive sincroniza ficheiros enquanto o Git e o conda trabalham neles, o que dá erros estranhos. Espaços e acentos nos caminhos também partem algumas ferramentas.

✔ **Verifica:** dentro da pasta vês `GUIA.md`, `README.md`, `environment.yml`, `data`, `notebooks`, `outputs` e `src`.

> O ficheiro `.gitignore` começa por um ponto, por isso o Explorador do Windows pode escondê-lo. Ativa "Ver → Mostrar → Itens ocultos" para o veres.

---

### Passo 0.2 — Instalar o Miniforge (o conda)

O conda instala o Python e as bibliotecas e mantém-nas separadas por projeto, em **ambientes**. Assim, o que instalas para este projeto não estraga outros.

1. Vai a <https://github.com/conda-forge/miniforge>, secção "Download", e descarrega o instalador para o teu sistema (Windows x86_64).
2. Corre o instalador e aceita as opções por defeito ("Just Me", pasta sugerida). **Não** precisas de marcar "Add to PATH".
3. No menu Iniciar, abre a **Miniforge Prompt**. É aqui que vais escrever os comandos de conda, Python e Jupyter.

✔ **Verifica:** na Miniforge Prompt, escreve
```
conda --version
```
e deve aparecer algo como `conda 24.x` ou `25.x`. O início da linha deve mostrar `(base)`: é o ambiente base, que não vais usar para trabalhar.

---

### Passo 0.3 — Instalar o Git

O Git guarda o histórico das alterações do projeto. O GitHub é o site onde esse histórico fica publicado.

1. Descarrega o Git em <https://git-scm.com/downloads> e instala-o com as opções por defeito. Só uma exceção: quando perguntar o nome do ramo inicial ("default branch"), escolhe **main**.
2. Fecha e volta a abrir a Miniforge Prompt, para ela reconhecer o Git.
3. Diz ao Git quem és (só se faz uma vez por computador). Usa o mesmo email da tua conta GitHub:
   ```
   git config --global user.name "O Teu Nome"
   git config --global user.email "o-teu-email@exemplo.com"
   ```

✔ **Verifica:**
```
git --version
git config --global --list
```
O primeiro comando mostra a versão. O segundo mostra o teu nome e email.

> **Privacidade:** o email fica visível em cada commit público. Se preferires, o GitHub dá-te um email anónimo (Settings → Emails → "Keep my email addresses private") que podes usar aqui.

---

### Passo 0.4 — Entrar na pasta do projeto pelo terminal

O terminal trabalha sempre "dentro" de uma pasta. Tens de o levar até à pasta do projeto com o comando `cd` (*change directory*).

```
cd C:\Users\<o-teu-nome>\projetos\incendios-monchique
```

Truque: escreve `cd ` (com espaço) e arrasta a pasta do Explorador para a janela. O caminho é escrito por ti.

✔ **Verifica:** escreve `dir` (no Mac/Linux: `ls`). Deve aparecer a lista de ficheiros do projeto, incluindo `environment.yml`.

---

### Passo 0.5 — Perceber o `environment.yml`

Antes de o usares, abre-o num editor de texto e lê-o. Cada linha tem uma função:

| Linha | O que faz |
| --- | --- |
| `name: incendios-monchique` | O nome do ambiente que vai ser criado |
| `channels: conda-forge` | De onde vêm os pacotes. O conda-forge tem as bibliotecas geoespaciais (GDAL, PROJ) compatíveis entre si |
| `python=3.12` | Fixa a versão do Python, para o projeto se comportar igual em qualquer computador |
| `geopandas>=1.0` | Tabelas com geometria: o centro do projeto |
| `pyogrio` | O "motor" que o GeoPandas usa para ler e escrever ficheiros (.gpkg, .shp) depressa |
| `matplotlib` | Gráficos e mapas estáticos |
| `mapclassify` | Classes para mapas coropléticos (quebras naturais, quantis…) — etapa 3 |
| `folium` | Mapas web interativos — etapa 6 |
| `contextily` | Mapas de fundo (OpenStreetMap, etc.) por baixo dos teus mapas |
| `jupyterlab` | A aplicação onde vais abrir os notebooks |
| `pip` | Outro instalador de pacotes, para o caso de faltar algum no conda-forge |

**Pergunta para o teu `notas.md`:** porque é que se fixa a versão do Python mas não a de cada biblioteca?

---

### Passo 0.6 — Criar e ativar o ambiente

Ainda na pasta do projeto, corre:
```
conda env create -f environment.yml
```
- `-f environment.yml` diz-lhe para ler a lista desse ficheiro.
- Demora alguns minutos e descarrega várias centenas de MB. Deixa-o acabar.

Quando terminar, **ativa** o ambiente:
```
conda activate incendios-monchique
```

✔ **Verifica:**
- O início da linha mudou de `(base)` para `(incendios-monchique)`.
- `conda env list` mostra o ambiente novo, marcado com `*`.
- `python -c "import geopandas, pyogrio, folium, mapclassify; print(geopandas.__version__)"` mostra uma versão `1.x` e nenhum erro.

> **Importante:** cada vez que abres uma Miniforge Prompt nova, ela começa em `(base)`. Tens sempre de fazer `cd` para a pasta e `conda activate incendios-monchique` antes de trabalhar.

---

### Passo 0.7 — Abrir o Jupyter e testar

Com o ambiente ativo e **na pasta raiz do projeto** (não dentro de `notebooks`), corre:
```
jupyter lab
```
Abre-se uma página no navegador. A janela do terminal tem de ficar aberta enquanto trabalhas: é ela que faz o Jupyter funcionar.

1. No painel da esquerda, entra em `notebooks` e abre `01_limites.ipynb`.
2. Corre a primeira célula de código (Shift + Enter).

✔ **Verifica:** a célula mostra a versão do GeoPandas (`1.x`) sem erros. No canto superior direito do notebook aparece "Python 3 (ipykernel)".

Para fechar o Jupyter: guarda o notebook, fecha o separador e, no terminal, carrega em **Ctrl + C** (confirma com `y` se perguntar).

> **Porque é que se abre a partir da raiz?** O notebook usa caminhos como `../data/raw/...`. O `..` quer dizer "a pasta acima de `notebooks`". Se abrires o Jupyter noutro sítio, os caminhos deixam de bater certo.

---

### Passo 0.8 — Transformar a pasta num repositório Git

Fecha o Jupyter (ou abre uma segunda Miniforge Prompt na mesma pasta). Depois:

1. Inicia o repositório:
   ```
   git init
   ```
   Isto cria uma pasta escondida `.git`, onde fica o histórico. Não lhe mexas.

2. Vê o estado:
   ```
   git status
   ```
   Aparece uma lista de ficheiros "untracked" (ainda não seguidos).

✔ **Verifica, com atenção:** a lista deve incluir `.gitignore`, `GUIA.md`, `README.md`, `environment.yml`, `notebooks/` e as pastas com `.gitkeep`. **Não** deve incluir ficheiros de dados de `data/raw` (como .gpkg ou .zip) nem `.ipynb_checkpoints`. Se aparecerem, o `.gitignore` não está a funcionar: pára e pergunta-me.

**Pergunta para o teu `notas.md`:** abre o `.gitignore`. Porque é que os dados ficam fora do GitHub? E para que servem os ficheiros `.gitkeep`? (Pista: o Git não guarda pastas vazias.)

3. Prepara os ficheiros e faz o primeiro commit:
   ```
   git add .
   git commit -m "estrutura inicial"
   ```
   - `git add .` escolhe tudo o que vai entrar no commit (o `.` quer dizer "esta pasta").
   - `git commit` grava uma "fotografia" do projeto, com uma mensagem.

✔ **Verifica:** `git log --oneline` mostra uma linha com `estrutura inicial`. `git status` diz "nothing to commit, working tree clean".

---

### Passo 0.9 — Criar o repositório no GitHub

1. Entra em <https://github.com> (cria conta se ainda não tiveres; escolhe um nome de utilizador profissional, porque vai aparecer no teu portfólio).
2. Carrega em **New repository** (o botão "+" no canto superior direito).
3. Preenche:
   - **Repository name:** `incendios-monchique`
   - **Description:** algo como "Wildfire exposure analysis in Monchique (Portugal) with Python and GeoPandas"
   - **Public**
   - **Não** marques "Add a README", ".gitignore" nem "license". O repositório tem de ficar **vazio**, porque estes ficheiros já existem na tua pasta. Se os criares lá também, o primeiro envio dá conflito.
4. Carrega em **Create repository**. O GitHub mostra uma página com um endereço do tipo `https://github.com/<o-teu-utilizador>/incendios-monchique.git`. Copia-o.

---

### Passo 0.10 — Ligar a pasta ao GitHub e enviar

De volta à Miniforge Prompt, na pasta do projeto:
```
git branch -M main
git remote add origin https://github.com/<o-teu-utilizador>/incendios-monchique.git
git push -u origin main
```
- `git branch -M main` garante que o ramo principal se chama `main`.
- `git remote add origin ...` diz ao Git onde fica a cópia online e dá-lhe o nome `origin`.
- `git push -u origin main` envia os commits. O `-u` memoriza o destino; a partir daqui basta escrever `git push`.

Da primeira vez, no Windows, abre-se uma janela do navegador para autorizares o acesso ao GitHub. Aceita. (No Mac/Linux, o GitHub pede um *personal access token* em vez da password: cria-o em Settings → Developer settings → Personal access tokens.)

✔ **Verifica:** recarrega a página do repositório no GitHub. Deves ver os ficheiros, o `README.md` mostrado por baixo, e as pastas `data/raw`, `data/processed`, `outputs` e `src` (cada uma só com o `.gitkeep`).

---

### Rotina diária (a partir de agora)

**Para começar a trabalhar:**
```
cd C:\Users\<o-teu-nome>\projetos\incendios-monchique
conda activate incendios-monchique
jupyter lab
```

**No fim de uma sessão ou de uma etapa:**
```
git status
git add <ficheiros que mudaste>
git commit -m "mensagem curta a dizer o que fizeste"
git push
```
Corre sempre o `git status` primeiro, para veres o que vais enviar.

---

### Se algo correr mal

| Problema | Causa provável | O que fazer |
| --- | --- | --- |
| `'conda' não é reconhecido…` | Estás no PowerShell ou na Linha de Comandos normal | Usa a **Miniforge Prompt** |
| `'git' não é reconhecido…` | A janela foi aberta antes de instalares o Git | Fecha-a e abre uma nova |
| `EnvironmentFileNotFound` | Não estás na pasta do projeto | Faz `cd` para a pasta (passo 0.4) |
| `ModuleNotFoundError: No module named 'geopandas'` | O ambiente não está ativo, ou o Jupyter foi aberto a partir do `(base)` | Fecha o Jupyter, `conda activate incendios-monchique`, abre de novo |
| `jupyter: command not found` | O mesmo: o ambiente não está ativo | `conda activate incendios-monchique` |
| Erro a criar o ambiente a meio | Falha de rede ou ambiente incompleto | `conda env remove -n incendios-monchique` e repete o passo 0.6 |
| `git push` rejeitado ("fetch first") | O repositório no GitHub não estava vazio | Pergunta-me antes de forçar alguma coisa |
| `Authentication failed` | Password em vez de token, ou janela de login fechada | Repete o push e autoriza no navegador (ou usa um token) |

Se o erro não estiver aqui, copia a mensagem **completa** do terminal e manda-ma.

---

**Ponto de controlo final da etapa 0:**
- [ ] `conda activate incendios-monchique` funciona e o prefixo da linha muda.
- [ ] O `01_limites.ipynb` abre no Jupyter e a primeira célula mostra o GeoPandas 1.x.
- [ ] `git log --oneline` mostra o commit `estrutura inicial`.
- [ ] O repositório aparece no GitHub com a estrutura de pastas.
- [ ] Respondeste às duas perguntas no `notas.md`.

Quando tudo estiver marcado, manda-me o link do repositório e as tuas respostas às perguntas. Depois passamos à etapa 1.

---

## Dados

Descarrega tudo para `data/raw/`. Saber encontrar estes dados também faz parte do projeto, por isso fica com os links anotados.

| Dados | Onde | O que descarregar |
| --- | --- | --- |
| CAOP (limites administrativos) | [DGT – CAOP](https://www.dgterritorio.gov.pt/cartografia/cartografia-tematica/caop) | A versão mais recente para Portugal Continental, em GeoPackage (.gpkg) |
| Áreas ardidas | [ICNF – Áreas ardidas (metadados)](https://geocatalogo.icnf.pt/metadados/area_ardida.html) | A série completa, 20 ficheiros `.zip`: `https://si.icnf.pt/shp/ardida_1975_1989`, `…_1990_1999`, `…_2000_2008` (inclui 2003) e um por ano de `…_2009` a `…_2025` (inclui 2018). Guarda-os, sem descompactar, em `data/raw/ardidas/`. A lista completa de links está no início do `02_areas_ardidas.ipynb` |
| BGRI 2021 (Censos) | [INE – download da BGRI 2021](http://mapas.ine.pt/download/index2021.phtml) | O ficheiro do município de Monchique (o código deverá ser 0809, mas confirma na página) |
| COS2023 (uso e ocupação do solo) | [SNIG – DGT](https://snig.dgterritorio.gov.pt/) | Procura "COS2023". O ficheiro nacional é grande; só vais precisar dele na etapa 4 |

---

## Etapa 1 — Limites de Monchique (notebook `01_limites.ipynb`)

**Aprendes:** o que é um GeoDataFrame, ler um GeoPackage com várias camadas, sistemas de coordenadas (CRS), filtrar linhas, calcular áreas e fazer um primeiro mapa.

**Produto:** `data/processed/monchique_freguesias.gpkg` e um mapa simples das freguesias.

---

## Etapa 2 — Histórico de áreas ardidas (notebook `02_areas_ardidas.ipynb`)

**Aprendes:** ler vários ficheiros com um ciclo, juntá-los (`pd.concat`), recortar à área de estudo (`clip`), corrigir geometrias inválidas e calcular áreas por ano.

**Produto:** uma tabela e um gráfico da área ardida por ano em Monchique, e um mapa com os perímetros de 2003 e 2018.

---

## Etapa 3 — População e edifícios (notebook `03_bgri.ipynb`)

**Aprendes:** explorar uma tabela grande, escolher variáveis, calcular densidades e fazer mapas coropléticos com classes (`mapclassify`).

**Produto:** mapas de população e de edifícios por subsecção estatística.

---

## Etapa 4 — Recorrência do fogo e interface com a floresta (notebook `04_exposicao.ipynb`)

**Aprendes:** sobreposições (`overlay`), buffers, junções espaciais (`sjoin`) e agregação com `groupby`.

**Produto:** para cada subsecção, quantas vezes ardeu (total ou parcialmente) e se está junto a floresta ou mato (classes da COS).

---

## Etapa 5 — Indicador de exposição (notebook `05_indicador.ipynb`)

**Aprendes:** combinar critérios num indicador simples e transparente, e passar de subsecção para freguesia.

**Produto:** um ranking das subsecções e das freguesias, com população e edifícios expostos.

---

## Etapa 6 — Mapas finais (notebook `06_mapas.ipynb` + QGIS)

**Aprendes:** composição cartográfica (título, legenda, escala, fonte, CRS) e mapas web com Folium.

**Produto:** `outputs/map_final.png` e `outputs/mapa_interativo.html`.

---

## Etapa 7 — Publicar

1. Completa o `README.md` (está em inglês de propósito).
2. Revê a checklist do plano do portfólio.
3. Publica a página no site e um post no LinkedIn com o mapa.
