Some entities are quite specific to the the [SDGs](https://github.com/SDG-InterfaceOntology/sdgio/wiki/The-SDGs) and their [Targets](https://github.com/SDG-InterfaceOntology/sdgio/wiki/The-Targets)(e.g. sustainable access systems) and will have classes in SDGIO itself. See [this page](https://github.com/SDG-InterfaceOntology/sdgio/wiki/Native-SDGIO-classes) for more discussion.

However, many classes should reside in domain ontologies. While some of these domains are covered by existing ontologies, others need ontological representation. The table below (which should be updated and extended) captures some of them and links to existing domain ontologies that can be used.

**Work in progress**

Domain | Relevant Targets | Relevant ontologies | Notes | Need for new ontologies
----|----|----|----|----
Environment and climate | |*[ENVO](www.environmentontology.org)* | Climate is work in progress | Unlikely
Populations and Communities | |*[PCO]()*| Human communities | Unlikely
Chemicals and waste || *[CHEBI]()*| | Unlikely
Informational entities|| IAO| | Unlikely, although substantial extension of some of IAO's branches may be needed.
Measurement, data collection, monitoring || OBI| | Unlikely, although extension of some of OBI's branches may be needed.
Diseases || IDO, DO | | Possible for other disease types
Hazards, accidents and exposures, disasters || ExO | Many hazards are classes in ontologies such as ENVO (e.g. `earthquake`) or PCO (e.g. 'population of grasshoppers' with a 'pest' disposition). Defining hazard as a disposition and importing may be the way to go here. | Yes
Food ||*[ENVO](www.environmentontology.org)* | ENVO is incubating some food classes (environments of many microbes). This domain needs its own ontology with better links to the FAO. | Yes
Qualities || PATO | 'impoverished', 'resilient', 'robust' belong here, perhaps. | Unlikely
Human social and economic processes || NA | processes such as education, agricultural activities, immunisation, enforcement, environmental conservation, and benefit sharing probably belong here. | Yes
Economic entities and processes | | | Links to [SEEA](http://unstats.un.org/unsd/envaccounting/seea.asp) are relevant here. | Yes
Legal entities and processes || IAO | For example: land rights, access rights, legally-binding policy documents | Yes




