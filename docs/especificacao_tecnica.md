# Data Mart SES — Especificação Técnica da Carga Incremental

## Objetivo e escopo

O processo leva os CSVs de prestação de contas das unidades de saúde, guardados no Google Drive, para quatro conjuntos de dados no BigData PE. A carga é incremental: cada execução grava só o que ainda não existe, identificado por IDs estáveis.

**No escopo**

- Arquivos `.csv` dentro das pastas "2. CSV" da árvore `Mês/Tipo de unidade/Unidade/2. CSV/`.
- Extração do contexto (mês, unidade, contrato, rubrica, tipo de arquivo) a partir dos nomes das pastas e dos arquivos.
- Gravação de cada linha de CSV com o conteúdo original, em JSON.
- Validações antes do envio e consulta posterior.

**Fora do escopo**

- Arquivos PCF (PDF), Excel e extratos bancários.
- Padronização das colunas de cada tipo de arquivo (valor, data, CNPJ com nome e tipo fixos).
- Atualização de um arquivo já carregado sem recarga completa (ver Limitações).

| Componente | Onde roda | Função |
| --- | --- | --- |
| `Gerar_Zip_SES_Colab.ipynb` | Google Colab | Compacta as pastas "CSV" do Drive num zip |
| `carga_incremental.ipynb` | BigData PE (Jupyter) | Lê os zips, monta as tabelas, valida e envia |
| `validacao_pos_carga.ipynb` | BigData PE (Jupyter) | Lê os conjuntos gravados, confere e mostra formas de consulta |
| `inventario_colunas.ipynb` | BigData PE (Jupyter) | Analisa os cabeçalhos e os formatos dos CSVs |

## Arquitetura

```
Google Drive ──▶ Gerar_Zip_SES_Colab (Colab) ──▶ SES.zip no Drive
                                                     │ upload para data/
                                                     ▼
validacao_pos_carga ◀── 4 conjuntos teste_ses_*_v1 ◀──▶ carga_incremental (BigData PE)
   (BigData PE)                                          lê os IDs gravados, envia só o que é novo
```

O Colab compacta as pastas "CSV" do Drive num zip, que é enviado para `data/` no BigData PE. A carga lê os IDs já gravados e envia só os registros novos. O ambiente do BigData PE não acessa o Google Drive diretamente, por isso o zip faz a ponte.

## Fonte de dados

Todo o contexto de um arquivo vem do seu caminho dentro do zip. O notebook localiza a pasta do mês em qualquer nível, então o zip pode ter pastas acima dela (`SES/`, `SES/SAS/`).

Exemplo: `03. Março/01. HOSPITAL/1. HOSPITAL TESTE - TST - CG 0002026/2. CSV/TESTE - contratos - 2026_03.csv`

| Nível | Exemplo | Regra | Resultado |
| --- | --- | --- | --- |
| 1 · Mês | `03. Março` | Remove o prefixo numérico e os acentos e procura na lista de meses | `mes = 3` |
| 2 · Tipo de unidade | `01. HOSPITAL` | Remove o prefixo, maiúsculas, sem acento | `tipo_unidade = HOSPITAL` |
| 3 · Unidade | `1. HOSPITAL TESTE - TST - CG 0002026` | Texto antes do contrato ou da rubrica; a sigla são 2 a 6 letras depois do último hífen | `nome_unidade = HOSPITAL TESTE`, `sigla = TST` |
| 3 · Contrato | `CG 0002026` | Aceita CG, C.G., C.G. N°, com ou sem separador; grava NNN/AAAA | `contrato = 000/2026` |
| 3 · Rubrica | `PORTARIA 544` | Primeira ocorrência de emenda, portaria, TA, Pró-Residência, Berços, Investimento, MAC ou "N DIAS" | `rubrica`, ou `CONTRATO PRINCIPAL` se não houver |
| 4 · Pasta de categoria | `2. CSV` | Só pastas cujo nome contém "CSV" | Filtro; PCF, Excel e Extrato são ignorados |
| 5 · Arquivo | `TESTE - contratos - 2026_03.csv` | Procura um dos 7 tipos conhecidos no nome | `categoria = CONTRATOS` |

O ano não aparece nas pastas e vem do parâmetro `ANO` do notebook.

### Tipos de arquivo

A categoria é o primeiro padrão que casa com o nome normalizado, nesta ordem. Um nome que não casa com nenhum vira `OUTROS: <nome>`.

| Categoria | Padrão (expressão regular) |
| --- | --- |
| DEMAIS DESPESAS PESSOAL | `DEMAIS DE?S?PESAS? (?:DE )?PESSOAL` |
| DEMAIS RECEITAS | `DEMAIS RECEITAS?` |
| DESPESAS GERAIS | `DE?S?PESAS? GERA` |
| TERMOS ADITIVOS | `TERMOS? ADITIVO` |
| DESPESA PESSOAL | `DE?S?PESAS? (?:DE )?PESSOAL` |
| CONTRATOS | `CONTRATO` |
| RECEITAS | `RECEITAS?` |

### Leitura de cada CSV

1. **Codificação:** tenta UTF-8, depois CP1252, depois Latin-1.
2. **Separador:** o mais frequente entre `;`, `,`, tabulação e `|` nas primeiras 40 linhas.
3. **Cabeçalho:** a primeira linha com pelo menos 60% do maior número de células preenchidas. Linhas de título acima da tabela são puladas.
4. **Limpeza:** tudo é lido como texto; colunas sem nome (`Unnamed`) e linhas totalmente vazias são descartadas. Nomes de coluna repetidos recebem sufixo (`VALOR`, `VALOR.1`).
5. **Serialização:** cada linha vira um JSON com o nome original de cada coluna e o valor como texto.

## Modelo de dados

São quatro conjuntos num esquema estrela: três dimensões e um fato. O fato tem uma linha para cada linha de CSV e aponta para as três dimensões. **As colunas são enviadas na ordem destas tabelas**, que é a ordem registrada nos metadados dos conjuntos; o Pypeline recusa outra ordem.

### teste_ses_competencia_v1

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `ano` | inteiro | Parâmetro `ANO` da carga |
| `mes` | inteiro | 1 a 12, da pasta do mês |
| `id_competencia_dim` | inteiro | Chave. ano × 100 + mês (ex.: 202603) |

### teste_ses_unidade_v1

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `nome_unidade` | texto | Nome da unidade, sem prefixo, sigla, contrato e rubrica |
| `sigla` | texto | Sigla tirada do nome da pasta; pode ser nula |
| `tipo_unidade` | texto | HOSPITAL, UPA, UPAE, OSS, CARRETA |
| `id_unidade_dim` | inteiro (60 bits) | Chave. Hash do nome normalizado da unidade |

### teste_ses_arquivo_v1

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id_arquivo_dim` | inteiro (60 bits) | Chave. Hash de ano, mês, unidade, contrato, rubrica e nome do arquivo |
| `categoria` | texto | Um dos 7 tipos, ou `OUTROS: <nome>` |
| `contrato` | texto | NNN/AAAA; pode ser nulo |
| `rubrica` | texto | Rubrica, ou `CONTRATO PRINCIPAL` |
| `nome_arquivo` | texto | Nome original do arquivo |
| `caminho_origem` | texto | Caminho a partir da pasta do mês |
| `cabecalho` | texto (JSON) | Lista das colunas do CSV, na ordem original |
| `qtd_linhas` | inteiro | Linhas de dados após a limpeza |
| `hash_sha256` | texto | SHA-256 do arquivo; detecta mudança de conteúdo |

### teste_ses_linha_csv_v1 (fato)

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id_competencia_dim` | inteiro | Referência à competência |
| `id_unidade_dim` | inteiro | Referência à unidade |
| `id_arquivo_dim` | inteiro | Referência ao arquivo |
| `num_linha` | inteiro | Posição da linha no arquivo, a partir de 1 |
| `dados` | texto (JSON) | A linha original: nome da coluna e valor como texto |

A chave do fato é o par (`id_arquivo_dim`, `num_linha`).

## Regras de identificadores

Cada ID é calculado a partir do conteúdo que identifica o registro, e não da ordem de leitura. Assim, o mesmo registro recebe o mesmo ID em qualquer carga, e a carga incremental consegue saber o que já existe.

| ID | Calculado a partir de | Exemplo |
| --- | --- | --- |
| `id_competencia_dim` | ano × 100 + mês | março de 2026 → `202603` |
| `id_unidade_dim` | `"UNIDADE"` + nome normalizado da unidade | HOSPITAL TESTE → inteiro fixo |
| `id_arquivo_dim` | `"ARQUIVO"` + ano + mês + nome da unidade + contrato + rubrica + nome do arquivo | o mesmo arquivo, no mesmo mês e remessa, sempre tem o mesmo ID |

**Função de hash:** as partes são normalizadas (maiúsculas, sem acento, espaços simples), unidas por `|` e passadas pelo SHA-256. Os primeiros 15 dígitos hexadecimais viram um inteiro de 60 bits, que cabe numa coluna inteira de 64 bits. Com alguns milhares de registros, a chance de dois registros diferentes terem o mesmo ID é desprezível. Mesmo assim, o notebook interrompe a carga se dois arquivos diferentes da mesma leitura tiverem o mesmo ID.

**Por que não usar os números das pastas:** os prefixos ("14.", "15.") mudam de um mês para outro para a mesma unidade, e a concatenação de números gera colisões (tipo 1 + unidade 11 e tipo 11 + unidade 1 dão 111).

**Consequência:** se o nome de uma unidade mudar entre meses (grafia diferente), ela passa a ter outro `id_unidade_dim`. A dimensão de unidades deve ser revisada a cada carga.

## Carga incremental

No modo `incremental`, o notebook compara os IDs calculados com os que já estão gravados e envia só o que é novo. Nada é apagado. No modo `completa`, apaga os quatro conjuntos (`truncate`) e envia tudo o que está nos zips.

1. **Ler todos os zips de `data/`** e calcular os IDs de cada competência, unidade e arquivo.
2. **Descartar repetições:** o mesmo arquivo (mesmo ID e mesmo hash) entra uma vez só, mesmo que esteja em mais de um zip. Dois arquivos diferentes com o mesmo ID interrompem a carga.
3. **Consultar o que já existe** com `consultar_dados` nos conjuntos de competência, unidade e arquivo.
4. **Classificar cada registro** pelas regras da tabela abaixo.
5. **Ordenar as colunas** como nos metadados de cada conjunto.
6. **Enviar com `ingerir_dados`**, na ordem competência, unidade, arquivo e linhas. Um conjunto sem nada novo é pulado.

| Registro | Situação | Ação no modo incremental |
| --- | --- | --- |
| Competência ou unidade | ID não existe | Envia |
| Competência ou unidade | ID já existe | Não envia; atributos não são atualizados |
| Arquivo | ID não existe (**novo**) | Envia o arquivo e todas as suas linhas |
| Arquivo | ID existe e o hash é igual (**igual**) | Não envia |
| Arquivo | ID existe e o hash é diferente (**alterado**) | Não envia; lista com ⚠ e pede recarga completa |

O arquivo alterado não é substituído porque o Pypeline só apaga um conjunto inteiro (`truncate`), e não as linhas de um arquivo. Enviar a versão nova sem apagar a antiga duplicaria as linhas.

**Zips em `data/`:** no modo incremental, os zips antigos podem ficar na pasta, porque o que já foi carregado é pulado. O mesmo arquivo com conteúdo diferente em dois zips interrompe a carga: deixe só o zip com a versão certa. A carga completa precisa que os zips somados tenham **todos** os meses, porque apaga o que não estiver neles.

## Procedimentos operacionais

### Limpeza inicial (uma vez)

Os conjuntos carregados antes desta versão usam IDs sequenciais, que colidem entre cargas. Eles precisam ser esvaziados uma vez.

1. No `carga_incremental.ipynb`, rodar a seção 0 com `LIMPAR = True`.
2. Voltar `LIMPAR` para `False`.
3. Fazer a primeira carga com o zip completo (`SES.zip`), em modo `incremental` ou `completa`: com os conjuntos vazios, os dois enviam tudo.

### Carga de um mês novo

1. Colocar os arquivos no Drive, na estrutura de pastas padrão.
2. Gerar o zip no Colab (`Gerar_Zip_SES_Colab.ipynb`). Pode ser o zip completo ou só das pastas novas.
3. Enviar o zip para `data/` no BigData PE.
4. Conferir `ANO`, manter `MODO = "incremental"` e rodar com `ENVIAR = False`: a seção 6 mostra o que é novo, igual e alterado.
5. Se estiver certo, rodar a seção 7 com `ENVIAR = True`.

### Recarga completa

Necessária quando um arquivo já carregado foi corrigido (estado **alterado**) ou quando uma regra de extração muda.

1. Garantir que os zips de `data/` tenham **todos** os meses.
2. Rodar com `MODO = "completa"` e `ENVIAR = True`.

### Carga no data mart

A seção 8 envia o mesmo conteúdo da seção 7 para o data mart `teste_ses_v1` com `ingerir_dados_datamart` (dimensões `competencia`, `unidade`, `arquivo` e fato `linha_csv`). Ela está comentada até o fim dos testes. Antes de usar, é preciso confirmar se `ingerir_dados_datamart` acrescenta ou substitui os dados: se substituir, a seção deve enviar as tabelas completas em vez de só o que é novo.

### Parâmetros

| Parâmetro | Padrão | Função |
| --- | --- | --- |
| `LIMPAR` | `False` | `True` esvazia os quatro conjuntos (só na limpeza inicial) |
| `ZIPS` | todos os `*.zip` de `data/` | Zips a carregar |
| `ANO` | `2026` | Ano da competência |
| `MODO` | `incremental` | `incremental` ou `completa` |
| `ENVIAR` | `False` | `False` só mostra a prévia |
| `CONJUNTOS` | `teste_ses_*_v1` | Nomes dos quatro conjuntos de destino |

## Validações e consulta

**Antes do envio** (`carga_incremental.ipynb`, seções 4 e 5):

- Perfil de cada tabela: tipo, nulos, vazios e distintos por coluna.
- Arquivos com erro de leitura e CSVs fora do padrão de pastas, indicando o zip de origem.
- Chaves sem duplicados; `id_competencia_dim` igual a ano × 100 + mês.
- Toda linha do fato aponta para uma competência, unidade e arquivo existentes.
- Soma de `qtd_linhas` igual ao total de linhas do fato.
- Arquivos sem linhas, com menos de 2 colunas, sem sigla ou sem contrato.
- Amostras de cada tabela e uma linha de cada categoria com o JSON aberto.

**Depois do envio** (`validacao_pos_carga.ipynb`):

- Lê os quatro conjuntos com `consultar_dados` e repete as checagens de chaves e integridade.
- Confere que `num_linha` vai de 1 a N em cada arquivo, que o JSON é válido e que as colunas batem com o cabeçalho.
- Compara hash e conteúdo de cada arquivo com o zip, remontando o CSV original.

**Consulta:** `consultar_dados(nome_conjunto, filtro=None, limite=None)` aceita a cláusula WHERE em `filtro`. O notebook de validação tem três formas prontas: o tabelão (fato com as três dimensões), `remontar(id_arquivo)` e `consultar(categoria=, mes=, sigla=, nome_unidade=)`, que abre o JSON em colunas. A última célula (4.4) recria um arquivo pelo nome (`NOME_ARQUIVO`), salva em `remontados/` em CP1252 com `;` e confere com o original encontrado nos zips de `data/`. A comparação é de colunas e valores: as colunas vazias e as linhas em branco do original não são recriadas.

```python
arq = pype.consultar_dados("teste_ses_arquivo_v1", filtro="categoria = 'CONTRATOS'")
ids = ", ".join(str(i) for i in arq["id_arquivo_dim"])
linhas = pype.consultar_dados("teste_ses_linha_csv_v1", filtro=f"id_arquivo_dim IN ({ids})")
```

## Limitações conhecidas

| Limitação | Efeito | Contorno atual |
| --- | --- | --- |
| Arquivo corrigido não é substituído no modo incremental | A versão antiga continua gravada | Recarga completa com os zips de todos os meses |
| Atributos de competência e unidade não são atualizados | Uma sigla corrigida depois não chega ao conjunto | Recarga completa |
| Ano vem de parâmetro | Um zip com meses de anos diferentes grava todos com o mesmo ano | Uma carga por ano |
| Unidade identificada pelo nome | Grafias diferentes da mesma unidade viram unidades diferentes | Revisar a dimensão de unidades a cada carga |
| Cabeçalho detectado por contagem de células | Em alguns arquivos, uma linha de dados é lida como cabeçalho (nomes de coluna como "251,68") | Identificar os arquivos no inventário de colunas |
| Envio manual do zip | O BigData PE não acessa o Google Drive diretamente | Gerar o zip no Colab e enviar para `data/` |
| Linhas de TOTAL mantidas | Somas feitas direto do JSON contam o total duas vezes | Filtrar na consulta |
