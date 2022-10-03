This simple/sloppy markup parser (**lsmp**) basically
seperate the data (text) parts and the markup parts
for those who have to deal with x/html crapy (crazy) specs.
Further parsing/treaments for data and markup can be done
in the lua script.

# Requirement and Installation

- lua >= 5.3
- gmake >= 4.3
- gcc >= 10.2.1

# Module: lom.lua

## Usage


## dom fields and methods

field|description
-----|-----------
`.` | tag name
`@` | attr
`&` | xlink table
`?` | errors
`*` | module
`+` | misc info (definition/declaration)

method|parameter|description
--------|--|---------
parse | txt |a simple/sloppy markup parser
xpath | |
drop |  |
select | |

## constants

constnat|description
--------|-----------
lom.mp | a simple/sloppy SAX to replace lxp
lom.doc | doctree for files, user's management
lom.singleton | area base br col \.\.\. etc\.

## functions


# Module: us.lua

# Module: XmlObject

# Module: lsmp


