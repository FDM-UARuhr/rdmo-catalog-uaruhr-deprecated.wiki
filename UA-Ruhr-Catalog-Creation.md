# Catalog Generation
## Quick Guide
- implement changes regarding content and presentation to tools/all_questions.xml
  - be sure, that all references to the domain, option sets and conditions are correct as well
- provide catalog information and composition within tools/cat_member.yaml
- run tools/auto_catalog_creation.py


## Detailed Guide
### Catalogs
In RDMO, catalogs are based on shallow structured XML-Files. Each file can only contain one complete catalog. Catalogs must be separated by having individual values for the path elements, uri attributes and the catalog > key element. The catalog is structured by definition of parent elements (e.g. `question A` has a defined parent `question set B`). The content and the order of the catalog is defined within each direct child of the root element `rdmo`, i.e. 'section`, `questionset` and `question`. Since maintaining repetitive content is labour intense and prone to errors this step was automated. 

For automatic generation, the content of all catalogs and the information about catalog composition is kept in tools/all_questions.xml and tools/cat_member.yaml, respectively. The latter additionally provides the catalog name and the value of the catalog > key element to automatically separate the catalog for RDMO. 

### Questions
#### editing content and structure
Question elements save their content in sub-elements shown below. 

| sub-element     | function |
|----------------|:----------:|
| text lang="en" | english question text |
| text lang="de" | german question text  |
| help lang="en" | english help text     |
| help lang="en" | german help text      |

These elements can be easily changed as they are not referenced by any other element. Information regarding the sequence of questions is kept in the following elements.

| sub-element     | function |
|----------------|:----------|
| questionset | refers to the parent element which in turn refers to its parent and so on |
| order | defines the numerical position at which the question is displayed  |
| path | a row of keys referring to the parent structure including the questions key sub-element, seperated by "/" |
| key | the individual questions key, separating the questions from its sibling elements in the same question set |
| uri (attribute of the question)| the sum of `uri_prefix` + `path` |

Be careful changing one of these as they reference each other and changes must be applied consistently. Lastly there are the sub-elements for the answer which will be given by the user.

| sub-element     | function |
|----------------|:----------|
| attribute | (mandatory) |
| widget_type | (mandatory) sets the input method for the user |
| value_type | (mandatory) sets the value type of the input |
| maximum | (optional) needs to be set depending on the `widget_type` |
| minimum | " |
| step | " |
| unit | " |
| optionset | " |
| condition | " |

The elements `attribute`, `optionset` and `condition` refer to elements in the respective files, e.g. rdmorganiser/conditions/rdmo.xml. If a new question is added with one or more of these, they need to be created in the respective files as well. They are organised very similar to question elements.

#### limits of this approach
The solution to maintaining the content of all catalogs in what is essentially one big catalog file comes along with limitations. **It is not possible to keep two different versions of the same question**, since currently there is no unique, independent identifier within the data model of RDMO. 