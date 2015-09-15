# Search within Metadata models

The bioCADDIE DDI is developing metadata models for the data and content being indexed.  These metadata models are being incorporated within the structure of the Elasticsearch documents being indexed.  The example below is from the [PDB dataset 1K0S](https://data.biocaddie.org/biocaddie/pdb/_search?q=dataItem.ID:1K0S) - [https://data.biocaddie.org/biocaddie/pdb/_search?q=dataItem.ID:1K0S](https://data.biocaddie.org/biocaddie/pdb/_search?q=dataItem.ID:1K0S).

## Citation Model Section
Inspecting the JSON document returned for the search above one can identify a number of sections within the returned **_source** data:
* **dataItem** - information about the data record itself
* **citation** - information about the primary citation(s) for the data record
* **identifiers** - the identifiers related to the data record
* **materialEntity** - information about material entities associated with the data record
* **organism** - information about organism associated with the data record
* **dataResource** - information about the data repository that houses this data record

The json representation of citation information is as follows:

"citation":  
&nbsp;&nbsp;&nbsp;&nbsp;{  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"DOI" : "doi:10.1038/nsb753",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"PMID" : "pmid:11799399",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"author" : {  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"name" : [  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"Griswold, I.J.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"Zhou, H.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"Matison, M.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"Swanson, R.V.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"McIntosh, L.P.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"Simon, M.I.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"Dahlquist, F.W."  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;},  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"firstPage" : "121",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"journal" : "Nat.Struct.Biol.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"journalISSN" : "1072-8368",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"lastPage" : "125",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"title" : "The solution structure and interactions of CheW from Thermotoga maritima.",  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"year" : "2002"  
}  

## Searching for specific citation information
In order to search specifically within the metadata model one needs to construct a search that targets the specific element to be searched.  

* Title search: [Thermotoga maritima](https://data.biocaddie.org/biocaddie/pdb/_search?q=citation.title:"Thermotoga maritima") <br>
    [https://data.biocaddie.org/biocaddie/pdb/_search?q=citation.title:"Thermotoga maritima"](https://data.biocaddie.org/biocaddie/pdb/_search?q=citation.title:"Thermotoga maritima")
* PMID search: [pmid:11799399](https://data.biocaddie.org/biocaddie/pdb/_search?q=citation.PMID:"pmid:11799399")<br>
    [https://data.biocaddie.org/biocaddie/pdb/_search?q=citation.PMID:"pmid:11799399"](https://data.biocaddie.org/biocaddie/pdb/_search?q=citation.PMID:"pmid:11799399")