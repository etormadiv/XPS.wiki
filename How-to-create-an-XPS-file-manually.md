#How to create an XPS file manually

To create an XPS file, you should follow the process described below.

Firstly, you should create an XML file and name it `FixedDocSec.fdseq`.

`FixedDocSec.fdseq` file must have a root XML element that have the name `FixedDocumentSequence`.

Example:

    <!-- FixedDocSec.fdseq -->
    <FixedDocumentSequence xmlns="http://schemas.microsoft.com/xps/2005/06">
     <DocumentReference Source="/Documents/1/FixedDoc.fdoc"/>
    </FixedDocumentSequence>

##FixedDocumentSequence
`FixedDocumentSequence` this is the root element of the `FixedDocSec.fdseq` file, and must have at least one inner `DocumentReference` element.
##DocumentReference
`DocumentReference` is an empty XML element contained within `FixedDocumentSequence` element. `DocumentReference` must have an attribute called `Source`, the value of `Source` attribute must be a relative URI that is pointing to FixedDoc file.

Example:

     <DocumentReference Source="/Documents/1/FixedDoc.fdoc"/>
