## Introduction
Here's what [Wikipedia](https://en.wikipedia.org/wiki/Cataloging_(library_science)) has to say about cataloging:
> In library and information science, cataloging (US) or cataloguing (UK) is the process of creating metadata representing information resources, such as books, sound recordings, moving images, etc. Cataloging provides information such as creator names, titles, and subject terms that describe resources, typically through the creation of bibliographic records. The records serve as surrogates for the stored information resources. Since the 1970s these metadata are in machine-readable form and are indexed by information retrieval tools, such as bibliographic databases or search engines. While typically the cataloging process results in the production of library catalogs, it also produces other types of discovery tools for documents and collections.

## What is MARC ?
MARC stands for "Machine-Readable Cataloging". It's a family of formats that libraries uses to catalog their ressources.

## IFLA-LRM (Library Reference Model)
![LRM diagram from Wikipedia](https://upload.wikimedia.org/wikipedia/commons/1/14/IFLA-LRM_Overview_of_Relationships.png)

## Implementation of LRM

## API
## Schema
### Entity
id | identiable_id | identiable_type | marc_record_id
--- | --- | --- | ---
integer | integer | string | integer


### Reference
id | type | entry | granularity | standard | language | script
--- | --- | --- | --- | --- | --- | ---
integer | string | string | string | string | string | string

