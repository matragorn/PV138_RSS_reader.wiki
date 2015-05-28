### FEED
Trieda Feed (implementuje IFeed) je reprezentáciou jedného kanálu

**Atribúty:**
+ **Title** Názov kanálu
+ **FeedURL** Adresa URL kanálu
+ **MainPageLink** Adresa na hlavnú stránku kanálu
+ **Description** Popis kanálu

***

### ARTICLE
Trieda Article (implementuje IArticle) je reprezentáciou jedného článku

**Atribúty:**
+ **Title** Názov článku
+ **URL** Adresa URL článku
+ **Description** Popis článku 
+ **PubDate** Dátum publikovania článku
+ **ParentFeed** Kanál, ktorému článok patrí
+ **Read** Článok má stav prečítaný/neprečítaný(východzie)
+ **Starred** Článok má stav obľúbený/nenastavené(východzie)

***

### CATEGORY
Trieda Category je implementáciou užívateľom spravovaných kategórií

**Atribúty:**
+ **ID** identifikátor, hodnota _null_ pokiaľ nie je kategória uložená
+ **Name** Názov kategórie
+ **Feeds** Zoznam kanálov v kategótií