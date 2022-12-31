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

class BaseDataRecord {
+string AmountType
+int? AccidentYear
}

class RawVariable{
+double[] Values
+string EstimateType
}

class IfrsVariable{
+double Value
+string EstimateType
+string EconomicBasis
}

class ImportIdentity{
+bool IsReinsurance
+string ValuationApproach
+int ProjectionPeriod
+(string, string) AocStep
+ImportScope ImportScope
}
IKeyed <|-- BaseDataRecord 
IPartitioned <|-- BaseDataRecord 
BaseVariableIdentity <|-- BaseDataRecord 
BaseVariableIdentity <|-- ImportIdentity
BaseDataRecord <|-- IfrsVariable
BaseDataRecord <|-- RawVariable
```

```mermaid
classDiagram
class IKeyed {
    +Guid Id

}
class IPartitioned {
    +Guid Partition
}

KeyedDimension <|-- DataNode
IPartitioned <|-- DataNode
```