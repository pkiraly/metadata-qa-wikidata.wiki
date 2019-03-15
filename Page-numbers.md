# 1. using article identifier as page number

## example 1

https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0179574

Citation: Vincent WJB, Harvie EA, Sauer J-D, Huttenlocher A (2017) _Neutrophil derived LTB4 induces macrophage aggregation in response to encapsulated Streptococcus iniae infection._ PLoS ONE 12(6): e0179574. https://doi.org/10.1371/journal.pone.0179574

RIS -- bad page number field (SP)
```
...
TY  - JOUR
Y1  - 2017/06/28
JF  - PLOS ONE
JA  - PLOS ONE
VL  - 12
IS  - 6
SP  - e0179574
EP  - 
ER  - 
...
```

BibTeX
```
@article{10.1371/journal.pone.0179574,
    journal = {PLOS ONE},
    publisher = {Public Library of Science},
    year = {2017},
    month = {06},
    volume = {12},
    pages = {1-16},
    ...
}
```

## example 2 [Q21820630](https://www.wikidata.org/wiki/Q21820630)

Hrynaszkiewicz Iain, Norton Melissa L, Vickers Andrew J, Altman Douglas G. _Preparing raw clinical data for publication: guidance for journal editors, authors, and peer reviewers_ BMJ 2010; 340 :c181 https://www.bmj.com/content/340/bmj.c181 (DOI: 10.1136/bmj.c181)

RIS - bad page number:
```
...
SP  - c181
...
```

BibTex - no page number, but `elocation-id` field:
```
@article {Hrynaszkiewiczc181,
...
	elocation-id = {c181},
...
}
```

DOI - bad page number:
```
    <j.1:startingPage>c181</j.1:startingPage>
    <j.2:pageStart>c181</j.2:pageStart>
    <j.1:endingPage>c181</j.1:endingPage>
    <j.2:pageEnd>c181</j.2:pageEnd>
```

Conclusion: if there is a BibTeX source available, and it doesn't have page number element, but elocation-id, use that. 

JATS defines `<elocation-id>` element as "replaces the start and end page elements just described for electronic-only publications;" (JATS is Journal Archiving and Interchange Tag Library. NISO JATS Version 1.1 (ANSI/NISO Z39.96-2015)  https://jats.nlm.nih.gov/archiving/tag-library/1.1/element/elocation-id.html)

In this journal (British Medical Journal) some article has a PDF version, (e.g. https://doi.org/10.1136/bmj.d1584, https://doi.org/10.1136/bmj.e1454, https://doi.org/10.1136/bmj.a494) where there are clearly page numbers. The journal provided RIS and BibTeX metadata does not contain page numbers in those cases.

# 2. wikidata contains extra info, which is not available elsewhere

Schroeder, Diana L.; Hoffman, Leslie A.; Fioravanti, Marie; Medley, Deborah Poskus; Zullo, Thomas G.; Tuite, Patricia K. _Enhancing Nurses' Pain Assessment to Improve Patient Satisfaction_ Orthopaedic Nursing: March/April 2016 - Volume 35 - Issue 2 - p 108–117. DOI: 10.1097/NOR.0000000000000226

Wikidata: `"P304":["108-17; quiz 118-9"]`

https://journals.lww.com/orthopaedicnursing/pages/articleviewer.aspx?year=2016&issue=03000&article=00010&type=abstract

curl -i -H "Accept: application/rdf+xml" http://data.crossref.org/10.1097/NOR.0000000000000226
```
    <bibo:pageStart>108</bibo:pageStart>
    <prism:startingPage>108</prism:startingPage>

    <bibo:pageEnd>117</bibo:pageEnd>
    <prism:endingPage>117</prism:endingPage>
```

.enw:
```
%P 108-117
```

.ris: the page numbers are missing

# 3. Wikidata uses page number field to add comment

Alain Pierret, Valéry Zeitoun, Hubert Forestier: _Irreconcilable differences between stratigraphy and direct dating cast doubts upon the status of Tam Pa Ling fossil._ Proceedings of the National Academy of Sciences Dec 2012, 109 (51) E3523; DOI: http://doi.org/10.1073/PNAS.1216774109, URL in journal: https://www.pnas.org/content/109/51/E3523, URL in Wikidata: https://www.wikidata.org/wiki/Q28710224

Wikidata:
```
E3523; author reply E3524–5
```

E3524–5 is not part of the article. It is a related article, which is also available in Wikidata:

Fabrice Demeter, Laura L. Shackelford, Kira E. Westaway, Philippe Duringer, Thongsa Sayavongkhamdy, and Anne-Marie Bacon: _Reply to Pierret et al.: Stratigraphic and dating consistency reinforces the status of Tam Pa Ling fossil_ PNAS December 18, 2012 109 (51) E3524-E3525; https://doi.org/10.1073/pnas.1217629109, URL in journal: https://www.pnas.org/content/109/51/E3524, URL in Wikidata: https://www.wikidata.org/wiki/Q28710226

These two articles are not interlinked with distinct properties. We could suppose, that the occurrence 'author reply' in other article's page number could reveal similar hidden links.

# Fixing issues - is that possible?

The Swedish National Heritage Board just launched a project called _Wikimedia Commons Data Roundtripping_ (https://outreach.m.wikimedia.org/wiki/GLAM/Newsletter/February_2019/Contents/Special_story). Roundtripping is the name of the workflow in which a cultural heritage institution publish their data in Wikimedia Commons, the users enrich these openly available media (such as adding translations of descriptive texts into other languages, identifying people, names and aliases, locations and subject matter or linking to authority data and using it to retrieve third party contributions from other memory organisations), then institutions ingest these data and update their original database.

Wikidata doesn't seem to be the platform where the data are generated, but rather it is a place where data created elsewhere are imported and maybe enriched. Additionally, the bibliographical data in general seems to have their own data flow: from different sources they are duplicated into different targets, such as DOI database(s), commercial discovery interfaces (Scopus, Web of Science, Google Scholar, Microsoft x (?), Springer Knowledge), institutional repositories, open data platforms (Wikidata, Wikipedia, DBPedia) etc. It is clear, that it would be impossible to fix the data in each platform, and probably the best place to fix them in their origin.

Who are responsible for metadata published in DOI database?

According to eRA's DOI experts Timo Gnadt and Sven Bingert DOI data is updated by the data providers, which are the institutions behind the landing page, thus in our case there are the publishers of the journals.

In one case I wrote a report to Springer Nature regarding to the page numbers for Wilkinson et al, _The FAIR Guiding Principles for scientific data management and stewardship_. Scientific Data volume 3, Article number: 160018 (2016)
https://www.nature.com/articles/sdata201618, but they did not reacted properly.

This project could provide Wikidata suggestions to fix the data in a format which could be used by bots to update the content. If such a fixing process is implemented, the Wikidata ingestion should be aware of the updated information, to be sure that they are not overwritten by a next ingestion process. Also these corrections should be sent to the publishers.