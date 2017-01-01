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
`FixedDocumentSequence` this is the root element, and must have at least one inner `FixedDocument` element.
##FixedDocument
##FixedDocumentSequence