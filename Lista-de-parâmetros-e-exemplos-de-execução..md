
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




