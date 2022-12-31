```mermaid
flowchart TD
    Constants/Enums --> DataModel/DataStructure
    Constants/Consts --> DataModel/DataStructure
    Constants/Enums -->  Constants/Validations
    Constants/Consts -->  Constants/Validations
    Constants/Validations -->  DataModel/DataStructure
    DataModel/DataStructure --> CalculationEngine
    DataModel/DataStructure --> Utils/EqualityComparers
    Utils/EqualityComparers --> Report/ReportConfigurationAndUtils
    DataModel/DataStructure --> Utils/Extensions
    Constants/Validations --> Utils/ApplicationMessage
    DataModel/DataStructure --> Utils/ApplicationMessage
    Utils/ApplicationMessage --> Utils/Extensions
    Utils/Extensions --> Utils/Queries
    Utils/Queries--> Report/ReportConfigurationAndUtils
    Report/ReportConfigurationAndUtils --> Report/ReportStorage
    Report/ReportStorage --> Report/ReportScopes
    Report/ReportScopes --> Report/ReportMutableScopes
    Report/ReportMutableScopes --> CalculationEngine
    Utils/EqualityComparers--> Import/ImportStorage
    Utils/ImportCalculationMethods--> Import/ImportStorage
    Utils/Queries --> Import/ImportStorage
    Import/ImportStorage --> Import/ImportScopeCalculation
    Import/ImportScopeCalculation --> Import/Importers
    Import/Importers --> CalculationEngine 
    DataModel/DataStructure --> Export/ExportConfiguration
    Export/ExportConfiguration --> CalculationEngine
    DataModel/DataStructure --> Utils/TestHelper
    Utils/TestHelper --> 
    CalculationEngine --> 
    template/InitSystemorphRefDataToMemory --> 
    template/InitSystemorphBaseToMemory --> 
    template/InitSystemorphToMemory --> template/CloseImportTemplate --> template/Reports

```