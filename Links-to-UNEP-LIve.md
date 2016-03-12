## SDG browser widget

The [UNEPLive portal](http://www.uneplive.org/portal) imports SDGIO and currently displays it in [an SDG portal tab](http://www.uneplive.org/portal#ontologies)

### SDGIO Edge Table
The sdgio.owl [edge table export](https://github.com/SDG-InterfaceOntology/sdgio/blob/master/src/reports/sdgio-edges.csv) is a very simple export of the relationships between classes in SDGIO. It includes the labels of the classes, their PURLs, and the relations connecting them in the following format:

subjectClass | subjectClassLabel | relationship | relationshipLabel | objectClass | objectClassLabel
-------------|-------------------|--------------|-------------------|-------------|-----------------
http://purl.unep.org/sdg/SDGIO_00000019 | exposure to contaminated lake flood | http://purl.obolibrary.org/obo/BFO_000005 | has part | http://purl.unep.org/sdg/SDGIO_00000018 | exposure to contaminated water

*Notes*
* The edge table export *does not* include synonym lists or other annotation properties present in the original OWL file.
* Upper level ontology classes (like "independent continuant") are present in this export. These are not likely to be of interest to most users: services importing the table should filter out most subject classes and object classes that are not of relevance to their use case.



