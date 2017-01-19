Démarche pour les tests

Générer documents avec statistiques (cf. “clothes_50.json”)
//Training data 
Générer Features sur nb_clicks, in_stock_b, in_promo_b
![](https://i.imgur.com/z62GFAU.png)
```bash
curl -XPUT 'http://localhost:8983/solr/corejouve/schema/feature-store' --data-binary "@/Users/<user>/Documents/featurejouve.json" -H 'Content-type:application/json'
```

http://localhost:8983/solr/corejouve/select?indent=on&q=*:*&wt=json&fl=id,score,[features%20store=jouvestore]








Génération du Model

curl -XPUT 'http://localhost:8983/solr/corejouve/schema/model-store' --data-binary "@/Users/<user>/Documents/jouvemodel.json" -H 'Content-type:application/json'

http://localhost:8983/solr/corejouve/schema/model-store



Vérifier que le solrConfig.xml est le même pour solr et solr+Ltr

<lib dir="${solr.install.dir:../../../..}/contrib/ltr/lib/" regex=".*\.jar" />
<lib dir="${solr.install.dir:../../../..}/dist/" regex="solr-ltr-\d.*\.jar" />

<queryParser name="ltr" class="org.apache.solr.ltr.search.LTRQParserPlugin"/>

<cache name="QUERY_DOC_FV"
       class="solr.search.LRUCache"
       size="4096"
       initialSize="2048"
       autowarmCount="4096"
       regenerator="solr.search.NoOpRegenerator" />

<transformer name="features" class="org.apache.solr.ltr.response.transform.LTRFeatureLoggerTransformerFactory">
  <str name="fvCacheName">QUERY_DOC_FV</str>
</transformer>




bin/solr start   : Démarrer sans ltr

bin/solr start  -Dsolr.ltr.enabled=true : Démarrer avec LTR



Première série de tests avec 50 documents, sortir 5 documents : 
Tests sur corrélation du ranking  
Tests corrélation entre documents sortis 

SOLR
SOLR+LTR
Humain


*:* + score
*:* + score
*:* + score
skirt
skirt
skirt
T-shirt
T-shirt
T-shirt
T-shirt Blue
T-shirt Blue
T-shirt Blue
female
female
female

Faire la deuxième série de tests : 
Ajouter 50 docs
Tests de corrélation du ranking

SOLR
SOLR+LTR
Humain


*:* 
*:* 
*:* 
skirt
skirt
skirt
T-shirt
T-shirt
T-shirt
T-shirt Blue
T-shirt Blue
T-shirt Blue
female
female
female

8) Refaire 3 fois la deuxième série 

