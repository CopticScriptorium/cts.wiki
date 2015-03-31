See notes in TEI-formatted wiki page for outstanding issues.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<rdf:RDF xmlns:lawd="http://lawd.info/ontology/"
         xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#"
         xmlns:cs="http://copticscriptorium.org"
         xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#"
         xmlns:cts="http://chs.harvard.edu/xmlns/cts"
         xmlns:dc="http://purl.org/dc/elements/1.1/"
         xmlns:dct="http://purl.org/dc/terms/">

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">Acephalous Work 22</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.A22.MONB_YA"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">Abraham Our Father</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XL (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XL"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript YA (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_YA"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript ZH (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_ZH"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">Not Because a Fox Barks</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:shenoute.AOF.MONB_XH/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript XH (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:shenoute.fox.MONB_XH"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">Letters to Apthonia</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BB (ANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.aph.MONB_BB"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">Letters to Thieving Nuns</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript BA (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:besa.nuns.MONB_BA"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">The Apophthegmata Patrum</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">White Monastery Manuscript EG (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:ap.001.MONB_EG"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">Gospel of Mark</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">Sahidica New Testament</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.mark.sahidica"/>
   </rdf:Description>

   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor">
      <rdf:type rdf:resource="http://lawd.info/ontology/ConceptualWork"/>
      <dc:title xml:lang="en">First Corinthians</dc:title>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica">
      <rdf:type rdf:resource="http://lawd.info/ontology/WrittenWork"/>
      <rdfs:label xml:lang="en">Sahidica New Testament</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/tei/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Diplomatic xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/paula/xml">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Normalized xml XML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/dipl/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Diplomatic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/norm/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Normalized HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/ana/html">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (Analytic HTML Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/reIannis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (reIANNIS Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   <rdf:Description rdf:about="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica/annis">
      <rdf:type rdf:resource="http://lawd.info/ontology/Edition"/>
      <rdfs:label xml:lang="en">Sahidica New Testament (ANNIS UI Edition)</rdfs:label>
      <lawd:embodies rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor"/>
      <dct:source rdf:resource="http://copticscriptorium.org/urn:cts:copticLit:nt.1cor.sahidica"/>
   </rdf:Description>
   
</rdf:RDF>
```