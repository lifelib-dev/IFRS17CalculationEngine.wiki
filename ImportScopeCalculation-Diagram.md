```mermaid
classDiagram

PvLocked <-- PvToIfrsVariable 
PvCurrent <-- PvToIfrsVariable 
RaLocked <-- RaToIfrsVariable 
RaLocked <-- TechnicalMargin
RaCurrent <-- RaToIfrsVariable 
CoverageUnitCashflow <-- MonthlyAmortizationFactorCashflow
MonthlyAmortizationFactorCashflow <-- CurrentPeriodAmortizationFactor
CurrentPeriodAmortizationFactor <-- DeferrableActual
CurrentPeriodAmortizationFactor <-- TechnicalMargin
ActualBase <-- Actual
ActualBase <-- AdvanceActual
ActualBase <-- OverdueActual
ActualBase <-- DeferrableActual
ActualBase <-- ActualExperienceAdjustmentOnPremium
ActualBase <-- TechnicalMargin
Actual <-- ActualToIfrsVariable 
AdvanceActual
OverdueActual
DeferrableActual
BeExperienceAdjustmentForPremium
ActualExperienceAdjustmentOnPremium
TechnicalMargin
AllocateTechnicalMargin
ContractualServiceMargin
LossComponent
LossRecoveryComponent

class PvToIfrsVariable{
PvLocked
PvCurrent
}

class RaToIfrsVariable{
RaCurrent
RaLocked
}


class ActualToIfrsVariable{
Actual
AdvanceActual
OverdueActual
}

class DeferrableToIfrsVariable{
DeferrableActual
}

class EaForPremiumToIfrsVariable{
BeEAForPremium
ActEAForPremium
}

class TmToIfrsVariable{
EconomicBasis
AmortizationFactor
Csms
Loss
}
class ComputeIfrsVarsOpenings{
CalculatedIfrsVariables
}
class ComputeIfrsVarsCashflows{
CalculatedIfrsVariables
}
class ComputeIfrsVarsActuals{
CalculatedIfrsVariables
}
   
    ActualToIfrsVariable <|-- ComputeIfrsVarsActuals
    DeferrableToIfrsVariable <|-- ComputeIfrsVarsActuals
    EaForPremiumToIfrsVariable <|-- ComputeIfrsVarsActuals
    TmToIfrsVariable <|-- ComputeIfrsVarsActuals
    PvToIfrsVariable <|-- ComputeIfrsVarsCashflows 
    RaToIfrsVariable <|-- ComputeIfrsVarsCashflows 
    DeferrableToIfrsVariable <|-- ComputeIfrsVarsCashflows 
    EaForPremiumToIfrsVariable <|-- ComputeIfrsVarsCashflows 
    TmToIfrsVariable <|-- ComputeIfrsVarsCashflows 
    TmToIfrsVariable <|-- ComputeIfrsVarsOpenings
    DeferrableToIfrsVariable  <|-- ComputeIfrsVarsOpenings
    ActualToIfrsVariable <|-- ComputeIfrsVarsOpenings
```