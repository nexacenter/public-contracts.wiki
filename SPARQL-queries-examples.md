Here there are some examples of SPARQL queries to be done on (our endpoint)[http://public-contracts.nexacenter.org/sparql]: 

# query per visualizzazioni 
## visualizzazione Azienda (data la p.iva, le query contano l'azienda solo come singolo!!)

* Importi aggiudicati suddivisi per PA (LABEL SOLVED!)
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT (SUM(?amount) as ?importoSommeVersate) ?PA SAMPLE(?label) as ?labelPA
WHERE {
 {
 SELECT DISTINCT * {
 ?bEntity gr:vatID "04145300010".
 ?tender pc:bidder ?bEntity.
 ?contract pc:awardedTender ?tender.
 ?contract pc:agreedPrice ?amount.
 ?contract pc:contractingAutority ?PA. 
}GROUP BY ?PA }

 ?PA rdfs:label ?label
}
```

* Importi  aggiudicati totali (da singolo)
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>


SELECT SUM(?amount) as ?sommeAggiudicate
WHERE{
SELECT DISTINCT *
WHERE {
  ?company <http://purl.org/goodrelations/v1#vatID> "00518460019".
  ?bid pc:bidder ?company.
  ?contract pc:awardedTender ?bid.
  ?contract pc:agreedPrice ?amount.
} ORDER BY ?contract
}
```
* Importi  liquidati totali (da singolo) 
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT SUM(?amount) as ?sommeAggiudicate
WHERE {
SELECT DISTINCT * 
WHERE {
  ?company <http://purl.org/goodrelations/v1#vatID> "06294960015".
  ?bid pc:bidder ?company.
  ?contract pc:awardedTender ?bid.
  ?contract payment:payment ?payment. 
  ?payment payment:netAmount ?amount.
}
}

```

* numero di contratti vinti divisi per PA (LABEL ok)
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT (COUNT(?contract) as ?nWonContracts) ?PA ?labelpa
WHERE 
{
 SELECT DISTINCT SAMPLE(?label) as ?labelpa ?contract ?PA
WHERE
{
 ?bEntity gr:vatID "06294960015".
 ?tender pc:bidder ?bEntity.
 ?contract pc:awardedTender ?tender; 
           pc:contractingAutority ?PA.
           ?PA rdfs:label ?label

}

}
```


## visualizzazione PA  (data la p.iva/CF della PA)
* Totale Importi liquidati da una PA
```
<!--- query annidata con distinct sennò conta tutto due volte ---!>

PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT SUM(?amount) as ?sommeLiquidate
WHERE {
SELECT DISTINCT *
WHERE {
  ?contractingAutority <http://purl.org/goodrelations/v1#vatID> "00518460019".
  ?contract pc:contractingAutority  ?contractingAutority.
  ?contract payment:payment ?payment.
  ?payment payment:netAmount ?amount.
} ORDER BY ?contract
}

```

* Totale Importi aggiudicati da una PA
```
<!--- query annidata con distinct sennò conta tutto due volte ---!>
#! 
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>


SELECT SUM(?amount) as ?sommeLiquidate
WHERE{
SELECT DISTINCT *
WHERE {
  ?contractingAutority <http://purl.org/goodrelations/v1#vatID> "00518460019".
  ?contract pc:contractingAutority  ?contractingAutority.
  ?contract pc:agreedPrice  ?amount.
} ORDER BY ?contract
}

```
* Importi aggiudicati divisi per tipo di procedura (LABEL SOLVED)
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT (SUM(?amount)) as ?totalAwardedPrice SAMPLE(?label) as ?labelProcType ?procType
WHERE {
 {
 SELECT DISTINCT *
{
  ?contractingAutority <http://purl.org/goodrelations/v1#vatID> "00518460019".
  ?contract pc:contractingAutority  ?contractingAutority.
  ?contract pc:procedureType ?procType.
  ?contract pc:agreedPrice ?amount.
} GROUP BY ?procType }

 ?procType rdfs:label ?label
}
```

* Importi  liquidati divisi per tipo di procedura (LABEL SOLVED)
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT (SUM(?amount)) as ?totalAwardedPrice SAMPLE(?label) as ?labelProcType ?procType
WHERE {
 {
 SELECT DISTINCT *
{
  ?contractingAutority <http://purl.org/goodrelations/v1#vatID> "00518460019".
  ?contract pc:contractingAutority  ?contractingAutority.
  ?contract pc:procedureType ?procType.
  ?contract payment:payment ?payment.
  ?payment payment:netAmount ?amount.
} GROUP BY ?procType }

 ?procType rdfs:label ?label
}
```

* Importi concordati sommati su azienda data una PA
```
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>



SELECT ?PA ?bidder (SUM(?price) as ?sommaPrezzi) (SAMPLE(?label) as ?nomeAzienda)
WHERE {
{
SELECT DISTINCT ?PA ?bidderVatID ?bidder ?price
WHERE {
 ?PA gr:vatID '00518460019'.
 ?contract pc:contractingAutority ?PA;
           pc:awardedTender ?tender;
           pc:agreedPrice ?price.
  ?tender pc:bidder  ?bidder.
 ?bidder gr:vatID   ?bidderVatID.

 } ORDER BY ?bidder ?price}

?bidder rdfs:label ?label.
}
```


#altre query 
* somma importi liquidati (data un'azienda) divisi per PA 
```
#!
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>

SELECT DISTINCT ?importoSommeVersate ?PA SAMPLE (?label)
WHERE {
 {
 SELECT ?PA (SUM(?amount) as ?importoSommeVersate) {
 ?bEntity gr:vatID "04145300010".
 ?tender pc:bidder ?bEntity.
 ?contract pc:awardedTender ?tender.
 ?contract payment:payment ?payment.
 ?payment payment:netAmount ?amount.
 ?contract pc:contractingAutority ?PA. 
}GROUP BY ?PA }
 
 ?PA rdfs:label ?label
} 
```

#prova query annidata per label 
```
#!
SELECT ?importoSommeVersate ?PA ?label
WHERE {
 {
 SELECT ?PA (SUM(?amount) as ?importoSommeVersate) {
 ?bEntity gr:vatID "04145300010".
 ?tender pc:bidder ?bEntity.
 ?contract pc:awardedTender ?tender.
 ?contract payment:payment ?payment.
 ?payment payment:netAmount ?amount.
 ?contract pc:contractingAutority ?PA. 
}GROUP BY ?PA }
 
 ?PA rdfs:label ?label


}
```