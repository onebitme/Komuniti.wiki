# What is Wikidata

```SQL
SELECT ?item ?itemLabel 
WHERE 
{
  ?item wdt:P31 wd:Q146.
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
}
```

| Item | Cat Name |
| ------------- | ------------- |
| [wd:Q28114532](https://www.wikidata.org/wiki/Q28114532)  | Nala  |
| wd:Q28114535 | Mr. White  |