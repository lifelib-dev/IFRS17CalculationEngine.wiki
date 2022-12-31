```mermaid
classDiagram
IKeyed <|-- BaseDataRecord 
IPartitioned <|-- BaseDataRecord 
BaseVariableIdentity <|-- BaseDataRecord 
BaseVariableIdentity <|-- ImportIdentity
BaseDataRecord <|-- IfrsVariable
BaseDataRecord <|-- RawVariable
```