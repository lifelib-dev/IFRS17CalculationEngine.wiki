```mermaid
classDiagram
class IKeyed {
    +Guid Id

}
class IPartitioned {
    +Guid Partition
}
class BaseVariableIdentity {
+string DataNode
+string AocType
+string Novelty
}
IKeyed <|-- BaseDataRecord 
IPartitioned <|-- BaseDataRecord 
BaseVariableIdentity <|-- BaseDataRecord 
BaseVariableIdentity <|-- ImportIdentity
BaseDataRecord <|-- IfrsVariable
BaseDataRecord <|-- RawVariable
```