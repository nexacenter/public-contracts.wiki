Here there are some examples of SPARQL queries to be done on [our SPARQL endpoint ](http://public-contracts.nexacenter.org/sparql). Please simply copy paste the code into our endpoint, then click "run query".  


## Company information (given vat id)
Substitute in the code "04145300010" with the desired vatId
* Total awarded amount for each public administration 
```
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

* Sum of awarded amount of all tenders 
```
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
* Sum of all paid amounts 
```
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

* Total number of won contracts divided for Public Administration
```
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


## information about a Public Administration (given administration vat Id)
* Totale Importi liquidati da una PA
```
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

* Sum of all awarded tenders called by the Administration
```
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
* Sum of paid amounts by the PA, divided for procedure type
```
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

* Total paid amounts divided for procedute type
```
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

* Sum of awarded amounts grpuped by awarded company 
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


#other queries
* Sum of paid amounts to a company (grouped by PA)
```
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
 *Example of federate query on spcdata endpoint 
```
PREFIX spc: <http://spcdata.digitpa.gov.it/>
SELECT DISTINCT ?pa ?uriSpc ?pec ?label
WHERE
{
  
 
 ?pa owl:sameAs ?uriSpc.
?pa <http://purl.org/goodrelations/v1#vatID> ?vatId.
?pa rdfs:label ?label.
 SERVICE <http://spcdata.digitpa.gov.it:8899/sparql> { 
  OPTIONAL {
?uriSpc spc:PEC ?pec.
} 
        }
    
}
LIMIT 100
```
* feredate query: sum of awarded amounts and pec from SPCdata
```
PREFIX gr:<http://purl.org/goodrelations/v1#>
PREFIX pc: <http://purl.org/procurement/public-contracts#>
PREFIX payment: <http://reference.data.gov.uk/def/payment#>
PREFIX spc: <http://spcdata.digitpa.gov.it/>

SELECT ?label SUM(?amount) as ?paidAmounts ?officialEmail
WHERE {
SELECT DISTINCT *
WHERE {


 ?contractingAutority <http://purl.org/goodrelations/v1#vatID> "00518460019".
 ?contractingAutority rdfs:label ?label.
 ?contractingAutority owl:sameAs ?uriSpc.
  SERVICE <http://spcdata.digitpa.gov.it:8899/sparql> { 
  OPTIONAL { ?uriSpc spc:PEC ?officialEmail.} 
  }
 ?contract pc:contractingAutority  ?contractingAutority.
 ?contract payment:payment ?payment.
 ?payment payment:netAmount ?amount.
} ORDER BY ?contract
} 
```