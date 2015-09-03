# Simple Search 

A search request can be executed using a simple URL construct:
[https://data.biocaddie.org/biocaddie/pdb/_search?q="Thermotoga maritima"](https://data.biocaddie.org/biocaddie/pdb/_search?q="Thermotoga maritima")

This URL can be decomposed into the following elements:  
<ul>
<li><b>bioCADDIE Elasticsearch URL:</b> https://data.biocaddie.org</li>
<dt> Test </dt>  
<li><b>Path to index:</b> /biocaddie/pdb</li>
<dt>The path defines the index or indices to search.</dt> 
<li><b>Command:</b> _search?</li>
<dt>Execute a search on the Elasticsearch endpoint.</dt>
<li><b>Query Request:</b> q="Thermotoga maritima"
<dt>This example searches for any record that contains "Thermotoga maritima" anywhere within the data record.
</ul>
