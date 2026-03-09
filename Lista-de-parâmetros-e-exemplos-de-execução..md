
# Lista de parâmetros: 
 
|   Parâmetro curto    | Parâmetro 	| Valor padrão 	| descrição | Observações |
|:---------------------	|:------------	|:-----------------	|:----------------	|:-----------	|
-x |  --differential | False  |  Update and Remove records according to a comparison between ArticleMeta ID\ s and the ID\  available in the search engine. It will consider the processing date as a compounded matching key collection+pid+processing_date. This option will run over the entire index, the parameters -p -f -u will not take effect when this option is selected.  |
-p |  --period  | |  index articles from specific period, use number of days.  | 
-f |  --from_date  | |  index articles from specific date. YYYY-MM-DD.  |
-n |  --load_indicators | False |  Load articles received citations and downloads while including or updating documents. It makes the processing extremelly slow. |
-u |  --until_date | |  index articles until this specific date. YYYY-MM-DD (default today). | 
-c |  --collection | None |  use the acronym of the collection eg.: spa, scl, col. |
-i |  --issn | None |  journal issn.  |
-d |  --delete | False |  delete query ex.: q=*:* (Lucene Syntax).  |


Exemplo de execução: 

Remover todos dos itens no índice: 

```shell 
update_search -d
```

Remover todos os itens de uma determinada coleção: 

```shell 
update_search -c scl -d
```

Indexar todos os registros novamente de uma coleção : 

```shell 
update_search -c scl
```


Indexar os dados com a diferença do índice em relação ao AM(Article Meta).

```shell 
update_search -c scl -x
```

Indexar os dados com a diferença do índice em relação ao AM(Article Meta), por um período de 7 dias:

```shell 
update_search -c scl -x -p 7
```


Indexar os dados de apenas um ISSN: 

```shell 
update_search -i 1413-8670
```
