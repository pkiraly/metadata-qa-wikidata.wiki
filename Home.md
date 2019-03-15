# Quality of bibliographic data in Wikidata

This research project aims to reveal some quality issues of the bibliographic data inside Wikidata.

Researchers (in alphabetic order): Péter Király and Jakob Voß 

## Research questions

### How have been the publication dates ([P577](https://www.wikidata.org/wiki/Property:P577)) recorded?
Date constraints: ISO form + qualifier

### Are all authors separated?

Author's fields:

* [P2093](https://www.wikidata.org/wiki/Property:P2093) author name string (20 323 764 occurrence)
* [P50](https://www.wikidata.org/wiki/Property:P50) author (3 243 664 occurrence)

### Country of origin ([P495](https://www.wikidata.org/wiki/Property:P495)) should have an instance of the following classes:
* country
* state
* cultural region
* regional organization
* continent
* fictional country

### Are page(s) ([P304](https://www.wikidata.org/wiki/Property:P304)) formatted correctly?

Expected: "a-b" where a <= b

### Strange characters in title (or elsewhere)

* https://www.wikidata.org/wiki/Q28821071: "Influence of the Probiotic Lactobacillus acidophilus NCFM and Lactobacillus rhamnosus HN001 on Proteolysis Patterns of Edam Cheese" -- #xe2 #x80 #xa8 before "and" and "of"
* https://www.wikidata.org/wiki/Q29042442: "Factor Analysis and Construct Validity of the Narcissistic Personality Inventory\" -- \ at the end

### Do the entities always have at least one class?

### How generic/specific are the classification terms?

# Useful links

* Metadata Assessment Zotero group: https://www.zotero.org/groups/488224/metadata_assessment
* The properties with count and category: https://docs.google.com/spreadsheets/d/1X8KYikJJUgG3mB3QH4b1YwkoneJUPhTqhjym-QPDp8k/edit#gid=612836364