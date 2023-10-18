If you want add new section:

![image](https://github.com/IRPTeam/eFaturaXSLT/assets/11927866/cecfa49b-f205-4bf2-874d-edd441e34f4c)

You have to add new row:

```xml
<AdditionalDocumentReference "urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2">
  <ID >1111111111111</ID>
  <IssueDate >0001-01-01</IssueDate>
  <DocumentTypeCode >AddSection</DocumentTypeCode>
  <DocumentType >Address</DocumentType>
  <DocumentDescription >Some address</DocumentDescription>
  <Attachment>
  <EmbeddedDocumentBinaryObject  mimeCode="" encodingCode="" characterSetCode="" filename=""/>
  </Attachment>
 </AdditionalDocumentReference>
 <AdditionalDocumentReference "urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2">
  <ID >1111111111111</ID>
  <IssueDate >0001-01-01</IssueDate>
  <DocumentTypeCode >AddSection</DocumentTypeCode>
  <DocumentType >Name</DocumentType>
  <DocumentDescription >Branch name</DocumentDescription>
  <Attachment>
   <EmbeddedDocumentBinaryObject  mimeCode="" encodingCode="" characterSetCode="" filename=""/>
  </Attachment>
 </AdditionalDocumentReference>
 <AdditionalDocumentReference "urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2">
  <ID >1111111111111</ID>
  <IssueDate >0001-01-01</IssueDate>
  <DocumentTypeCode >AddSection</DocumentTypeCode>
  <DocumentType >Title</DocumentType>
  <DocumentDescription >BranchTitle</DocumentDescription>
  <Attachment>
   <EmbeddedDocumentBinaryObject  mimeCode="" encodingCode="" characterSetCode="" filename=""/>
  </Attachment>
 </AdditionalDocumentReference>
```

Where AddSection - special placeholders. If template find it, then it start to search `DocumentType`:
 - Title
 - Name
 - Address
And fill new table with value at `DocumentDescription`