# Dados abertos SES — carga no BigData PE

Leva os CSVs de prestação de contas das unidades de saúde, guardados no Google Drive, para quatro conjuntos de dados no BigData PE. A carga é incremental: cada execução grava só o que ainda não existe, identificado por IDs estáveis.

A especificação completa está em [`docs/especificacao_tecnica.md`](docs/especificacao_tecnica.md).

## Fluxo

```
Google Drive (pasta SES)
  └─▶ notebooks/Gerar_Zip_SES_Colab.ipynb   (Google Colab)  → SES.zip no Drive
        └─▶ upload manual para data/ no BigData PE
              └─▶ notebooks/carga_incremental.ipynb   (BigData PE) → conjuntos teste_ses_*_v1
                    └─▶ notebooks/validacao_pos_carga.ipynb   (BigData PE) → conferência e consultas
```

O ambiente do BigData PE não acessa o Google Drive diretamente, por isso o zip faz a ponte.

## Notebooks

| Notebook | Onde roda | Função |
| --- | --- | --- |
| `Gerar_Zip_SES_Colab.ipynb` | Google Colab | Compacta as pastas "CSV" do Drive num zip |
| `carga_incremental.ipynb` | BigData PE | Lê todos os zips de `data/`, monta as tabelas, valida e envia |
| `validacao_pos_carga.ipynb` | BigData PE | Lê os conjuntos gravados, confere com o zip e mostra formas de consulta |
| `inventario_colunas.ipynb` | BigData PE | Analisa cabeçalhos e formatos dos CSVs |

## Conjuntos de destino

| Conjunto | Conteúdo | Chave |
| --- | --- | --- |
| `teste_ses_competencia_v1` | Ano e mês | `id_competencia_dim` = ano × 100 + mês |
| `teste_ses_unidade_v1` | Nome, sigla e tipo da unidade | `id_unidade_dim` = hash do nome |
| `teste_ses_arquivo_v1` | Categoria, contrato, rubrica, origem e cabeçalho de cada CSV | `id_arquivo_dim` = hash de ano, mês, unidade, contrato, rubrica e nome |
| `teste_ses_linha_csv_v1` | Cada linha de CSV em JSON | (`id_arquivo_dim`, `num_linha`) |

## Como rodar

**Primeira vez**
1. `carga_incremental.ipynb`, seção 0: `LIMPAR = True`, rodar, voltar para `False`.
2. Colocar o `SES.zip` completo em `data/` e rodar com `ENVIAR = True`.

**Mês novo**
1. Gerar o zip no Colab e enviar para `data/` (os zips antigos podem ficar lá).
2. Conferir `ANO`, manter `MODO = "incremental"`, rodar com `ENVIAR = False` e olhar a seção 6.
3. Rodar a seção 7 com `ENVIAR = True`.

**Arquivo corrigido** (aparece como "alterado"): recarga completa, com `MODO = "completa"` e o zip de todos os meses.

## Testes

`tests/TESTE - contratos - 2026_03.csv` é um CSV de contratos com dados fictícios, no mesmo formato dos arquivos reais (CP1252, `;`, 22 colunas). Para usar, coloque em `03. Março/01. HOSPITAL/1. HOSPITAL TESTE - TST - CG 0002026/2. CSV/`.

## O que não vai para o repositório

Dados (`data/`, zips, CSVs reais) e credenciais ficam fora, pelo `.gitignore`. Os notebooks são versionados sem as saídas das células.
