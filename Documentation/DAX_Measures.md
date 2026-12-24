# 📐 DAX Measures Reference

The semantic model defines **596 measures**, all in one calculated table
(**`Measurs Table`**), organized into display folders (`Financial dashboards`,
`Operations dashboards`) plus the core business-logic measures.

Notation used below:
- `[… PY]` → Prior-Year window measure (364-day shift)
- `[… PM]` → Prior-Month window measure (30-day shift)
- `… PP` → difference in percentage points
- `… Target` / `… Status` → benchmark value / on-target status flag

---

## 🏥 Period & Capacity Context

```dax
Reporting Days        = DISTINCTCOUNT ( DimDate[DateKey] )
Reporting Months      = DISTINCTCOUNT ( DimDate[YearMonthSort] )
Reporting Hours       = [Reporting Days] * 24
Total Hospitals       = DISTINCTCOUNT ( DimFacility[FacilityKey] )
Total Licensed Beds   = SUM ( DimFacility[LicensedBeds] )
Baseline In-Service Beds = SUM ( DimFacility[BaselineStaffedBeds] )

Reporting Start Date  = MIN ( DimDate[Date] )
Reporting End Date    = MAX ( DimDate[Date] )
Last Reporting Month  = FORMAT ( MAX ( DimDate[Date] ), "MMMM yyyy" )
```

Bed-day capacity measures:

```dax
Licensed Bed Days           = SUM ( FactOperationsDaily[LicensedBeds] )
Staffed Bed Days           = SUM ( FactOperationsDaily[StaffedBeds] )
In-Service Bed Hours       = SUM ( FactOperationsDaily[InServiceBedHours] )
Occupied Bed Hours         = SUM ( FactOperationsDaily[OccupiedBedHours] )
Unoccupied In-Service Bed Hours = [In-Service Bed Hours] - [Occupied Bed Hours]
In-Service Bed Days        = [In-Service Bed Hours] / 24
Occupied Bed Days          = [Occupied Bed Hours] / 24
Operations Patient Days    = SUM ( FactOperationsDaily[PatientDays] )
```

---

## 👥 Patient & Encounters

```dax
Total Encounters            = SUM ( FactPatientDaily[EncounterCount] )
Inpatient Admissions        = SUM ( FactPatientDaily[InpatientAdmissions] )
Inpatient Discharges        = SUM ( FactPatientDaily[DischargeCount] )
Outpatient Visits           = SUM ( FactPatientDaily[OutpatientVisits] )
ED Visits                   = SUM ( FactPatientDaily[EDVisits] )
Observation Visits          = SUM ( FactPatientDaily[ObservationVisits] )
Total Ambulatory Encounters = [Outpatient Visits] + [ED Visits] + [Observation Visits]
Patient Gross Charges       = SUM ( FactPatientDaily[GrossInpatientCharges] )
                              + SUM ( FactPatientDaily[GrossEDCharges] )
                              + SUM ( FactPatientDaily[GrossOtherOutpatientCharges] )
```

Encounter mix & averages — `Inpatient/Outpatient/ED/Observation Encounter Mix %`,
`Average Daily Encounters / Admissions / Discharges / ED Visits`,
`Average Monthly Encounters`, `Encounters per Hospital`.

LOS & case mix:

```dax
Total LOS Days        = SUM ( FactPatientDaily[TotalLengthOfStayDays] )
Eligible LOS Discharges = SUM ( FactPatientDaily[EligibleLOSDischarges] )
Average Length of Stay = DIVIDE ( [Total LOS Days], [Eligible LOS Discharges] )

Total DRG Weight        = SUM ( FactPatientDaily[DRGWeightSum] )
Eligible DRG Discharges = SUM ( FactPatientDaily[CMIEligibleDischarges] )
Case Mix Index          = DIVIDE ( [Total DRG Weight], [Eligible DRG Discharges] )
```

Appointments: `Scheduled Appointments`, `No-Show Appointments`, `Appointment No-Show Rate %`.

### Emergency Department

```dax
ED Visit Count                     = [ED Visits]
ED Admissions                      = SUM ( FactPatientDaily[EDAdmittedCount] )
ED Admission Rate %                = DIVIDE ( [ED Admissions], [ED Visit Count] )
Average Door-to-Provider Minutes   = DIVIDE ( SUM ( FactPatientDaily[TotalEDWaitMinutes] ),
                                              SUM ( FactPatientDaily[EDWaitEligibleCount] ) )
Average ED Boarding Minutes        = DIVIDE ( SUM ( FactPatientDaily[TotalBoardingMinutes] ),
                                              SUM ( FactPatientDaily[BoardedPatientCount] ) )
Average ED Boarding Hours          = [Average ED Boarding Minutes] / 60
Left Without Being Seen            = SUM ( FactPatientDaily[LWBSCount] )
LWBS Rate %                       = DIVIDE ( [Left Without Being Seen], [ED Visit Count] )
ED Visits per Reporting Day       = DIVIDE ( [ED Visit Count], [Reporting Days] )
```

---

## 💰 Financial

```dax
Actual Amount = SUM ( FactFinanceDaily[ActualAmount] )
Budget Amount = SUM ( FactFinanceDaily[BudgetAmount] )
```

PL-group rollups (via `CALCULATE` + `KEEPFILTERS` on `DimGLAccount[PLGroup]`):

```dax
Net Patient Service Revenue = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Net patient revenue" ) )
Other Operating Revenue     = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Other operating revenue" ) )
Operating Revenue           = [Net Patient Service Revenue] + [Other Operating Revenue]

Labor and Benefits Expense  = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Labor" ) )
Medical Supply Expense     = CALCULATE ( [Actual Amount], DimGLAccount[PLGroup] = "Medical Supplies" )
Pharmaceutical Expense     = CALCULATE ( [Actual Amount], DimGLAccount[PLGroup] = "Pharmaceutical" )
Supplies and Medication Expense = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Supplies" ) )
Purchased Services Expense = CALCULATE ( [Actual Amount], DimGLAccount[PLGroup] = "Purchased Services" )
Administrative Expense     = CALCULATE ( [Actual Amount], DimGLAccount[PLGroup] = "Administrative" )
Utilities Expense          = CALCULATE ( [Actual Amount], DimGLAccount[PLGroup] = "Utilities" )
Maintenance Expense        = CALCULATE ( [Actual Amount], DimGLAccount[PLGroup] = "Maintenance" )
Other Operating Expenses   = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Other expenses" ) )
Depreciation and Amortization = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Depreciation" ) )

Operating Expenses         = CALCULATE ( [Actual Amount], KEEPFILTERS ( DimGLAccount[AccountType] = "Expense" ) )
Operating Income           = [Operating Revenue] - [Operating Expenses]
Operating EBITDA Proxy     = [Operating Income] + [Depreciation and Amortization]
```

Cost structure & margins:

```dax
Variable Operating Costs   = CALCULATE ( [Operating Expenses], DimGLAccount[VariableCostFlag] = TRUE () )
Fixed Operating Costs       = [Operating Expenses] - [Variable Operating Costs]
Contribution Margin        = [Operating Revenue] - [Variable Operating Costs]

Operating Margin %          = DIVIDE ( [Operating Income], [Operating Revenue] )
Operating EBITDA Margin %   = DIVIDE ( [Operating EBITDA Proxy], [Operating Revenue] )
Contribution Margin %       = DIVIDE ( [Contribution Margin], [Operating Revenue] )
```

Cost-ratio measures: `Labor Cost %`, `Supply Cost %`, `Pharmaceutical Cost %`,
`Operating Expense Ratio %`, `Fixed Cost %`, `Variable Cost %`,
`Patient Revenue Contribution %`.

Per-unit productivity: `Revenue per Encounter`, `Expense per Encounter`,
`Operating Income per Encounter`, `Revenue per Hospital`,
`Revenue per Reporting Day`, `Revenue per In-Service Bed-Day`.

### Budget & Variance

```dax
Budget Net Patient Revenue    = CALCULATE ( [Budget Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Net patient revenue" ) )
Budget Other Operating Revenue = CALCULATE ( [Budget Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Other operating revenue" ) )
Budget Operating Revenue      = [Budget Net Patient Revenue] + [Budget Other Operating Revenue]
Budget Operating Expenses     = CALCULATE ( [Budget Amount], KEEPFILTERS ( DimGLAccount[AccountType] = "Expense" ) )
Budget Operating Income       = [Budget Operating Revenue] - [Budget Operating Expenses]
Budget Operating Margin %     = DIVIDE ( [Budget Operating Income], [Budget Operating Revenue] )
Budget Labor Cost            = CALCULATE ( [Budget Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Labor" ) )
Budget Supply Cost           = CALCULATE ( [Budget Amount], KEEPFILTERS ( DimGLAccount[PLGroup] = "Supplies" ) )
```

Variance & achievement: `Revenue Budget Variance` / `%`, `Expense Budget Variance` / `%`,
`Income Budget Variance` / `%`, `Margin Budget Variance PP`, `Labor Budget Variance`,
`Supply Budget Variance`, `Revenue Budget Achievement %`, `Income Budget Achievement %`.

### P&L Statement & Bridge visuals (Financial dashboards folder)

```dax
Statement Actual =
DIVIDE ( SWITCH ( SELECTEDVALUE ( IncomeStatement[Ordinal] ),
    1, [Net Patient Service Revenue],
    2, [Other Operating Revenue],
    3, [Labor and Benefits Expense],
    4, [Supplies and Medication Expense],
    5, [Net Patient Service Revenue] + [Other Operating Revenue] - [Operating Income]
         - [Labor and Benefits Expense] - [Supplies and Medication Expense],
    [Operating Income] ), 1000000 )

Income bridge amount =
SWITCH ( SELECTEDVALUE ( IncomeBridge[Ordinal] ),
    1, [Budget Operating Income],
    2, [Revenue Budget Variance],
    3, [Labor Budget Variance],
    4, [Supply Budget Variance],
    5, [Other expense variance] )
```

Also: `Statement Budget`, `Statement variance`, `Statement color`,
`Revenue in millions`, `Income in millions`, `Billed in millions`,
compact K-formatters (`Total Encounters compact`, `Inpatient Admissions compact`,
`Outpatient Visits compact`, `ED Visits compact`), and the "… label" M/B-formatters
(`Operating Revenue label`, `Operating Income label`, `Revenue Budget Variance label`, …).

---

## 🧾 Revenue Cycle (RCM)

```dax
Gross Patient Charges        = SUM ( FactRevenueCycleDaily[GrossCharges] )
Allowed Amount              = SUM ( FactRevenueCycleDaily[AllowedAmount] )
RCM Net Revenue            = [Allowed Amount]
Contractual Adjustments     = SUM ( FactRevenueCycleDaily[ContractualAdjustments] )
Denial Write-Off Amount     = SUM ( FactRevenueCycleDaily[DenialWriteOffAmount] )
Denial Recovery Amount      = SUM ( FactRevenueCycleDaily[DenialRecoveryAmount] )
Claims Submitted           = SUM ( FactRevenueCycleDaily[SubmittedClaimCount] )
Claims Adjudicated         = SUM ( FactRevenueCycleDaily[AdjudicatedClaimCount] )
Eligible Clean Claims      = SUM ( FactRevenueCycleDaily[CleanClaimEligibleCount] )
Clean Claims               = SUM ( FactRevenueCycleDaily[CleanClaimCount] )
Non-Clean Claims           = [Eligible Clean Claims] - [Clean Claims]
Initial Denied Claims      = SUM ( FactRevenueCycleDaily[DeniedClaimCount] )
Initial Denied Amount      = SUM ( FactRevenueCycleDaily[DeniedAmount] )
Average Initial Denied Amount = DIVIDE ( [Initial Denied Amount], [Initial Denied Claims] )
Resolved Appeals           = SUM ( FactRevenueCycleDaily[ResolvedAppealCount] )
Appeals Successful         = SUM ( FactRevenueCycleDaily[SuccessfulAppealCount] )
Unsuccessful Resolved Appeals = [Resolved Appeals] - [Appeals Successful]
Insurance Payments         = SUM ( FactRevenueCycleDaily[InsurancePayments] )
Patient Payments            = SUM ( FactRevenueCycleDaily[PatientPayments] )
Total Gross Collections    = [Insurance Payments] + [Patient Payments]
Matured Cohort Collections = SUM ( FactRevenueCycleDaily[MaturedCohortCollections] )
Matured Cohort Collectible = SUM ( FactRevenueCycleDaily[MaturedCollectibleAmount] )
Net Collections            = [Matured Cohort Collections]
```

Aging balances (snapshot at period end via `REMOVEFILTERS ( DimDate )` + `MAX` DateKey):
`Opening A/R`, `Closing A/R`, `Closing Billed A/R`, `A/R 0-30/31-60/61-90/91-120/Above 120 Days`,
`Unbilled A/R`, `DNFB Amount`, `A/R Above 60/90 Days`, and their `%` of Billed A/R,
`A/R Movement` / `%`.

Rates & efficiency:

```dax
Net Collection Rate %          = DIVIDE ( [Matured Cohort Collections], [Matured Cohort Collectible] )
Insurance Collection Contribution % = DIVIDE ( [Insurance Payments], [Total Gross Collections] )
Patient Collection Contribution %   = DIVIDE ( [Patient Payments], [Total Gross Collections] )
Contractual Adjustment Ratio %      = DIVIDE ( [Contractual Adjustments], [Gross Patient Charges] )
Allowed Amount to Gross Charges %   = DIVIDE ( [Allowed Amount], [Gross Patient Charges] )
Net Revenue to Gross Charges %      = DIVIDE ( [RCM Net Revenue], [Gross Patient Charges] )
Denial Write-Off Rate %             = DIVIDE ( [Denial Write-Off Amount], [RCM Net Revenue] )
Initial Denial Rate %              = DIVIDE ( [Initial Denied Claims], [Claims Adjudicated] )
Clean Claim Rate %                = DIVIDE ( [Clean Claims], [Eligible Clean Claims] )
Appeal Success Rate %             = DIVIDE ( [Appeals Successful], [Resolved Appeals] )
```

Trailing-3M & days-in-A/R pattern:

```dax
Trailing 3M RCM Net Revenue =
VAR LastDay  = MAX ( DimDate[Date] )
VAR StartDay = EOMONTH ( LastDay, -3 ) + 1
RETURN CALCULATE ( [Allowed Amount], FILTER ( ALL ( DimDate ),
        DimDate[Date] >= StartDay && DimDate[Date] <= LastDay ) )

Average Daily Net Patient Revenue = DIVIDE ( [Trailing 3M RCM Net Revenue], [Trailing 3M Reporting Days] )
Net Days in A/R = DIVIDE ( [Closing A/R], [Average Daily Net Patient Revenue] )
DNFB Days       = DIVIDE ( [DNFB Amount], [Average Daily Net Patient Revenue] )
```

---

## 🩺 Clinical Quality

```dax
Eligible Index Discharges           = SUM ( FactQualityDaily[EligibleReadmissionDischarges] )
Readmitted Index Discharges         = SUM ( FactQualityDaily[ReadmissionCount] )
30-Day Readmission Rate %           = DIVIDE ( [Readmitted Index Discharges], [Eligible Index Discharges] )

Eligible Mortality Discharges       = SUM ( FactQualityDaily[EligibleMortalityDischarges] )
Inpatient Deaths                    = SUM ( FactQualityDaily[InpatientDeaths] )
Inpatient Mortality Rate %          = DIVIDE ( [Inpatient Deaths], [Eligible Mortality Discharges] )

Patient Falls                       = SUM ( FactQualityDaily[PatientFalls] )
Falls per 1,000 Patient Days       = DIVIDE ( [Patient Falls] * 1000, [Clinical Patient Days] )

CLABSI Events                      = SUM ( FactQualityDaily[CLABSIEvents] )
Central Line Days                  = SUM ( FactQualityDaily[CentralLineDays] )
CLABSI Rate per 1,000 Line Days   = DIVIDE ( [CLABSI Events] * 1000, [Central Line Days] )

CAUTI Events                       = SUM ( FactQualityDaily[CAUTIEvents] )
Urinary Catheter Days             = SUM ( FactQualityDaily[CatheterDays] )
CAUTI Rate per 1,000 Catheter Days = DIVIDE ( [CAUTI Events] * 1000, [Urinary Catheter Days] )

Central Line Utilization Ratio    = DIVIDE ( [Central Line Days], [Clinical Patient Days] )
Catheter Utilization Ratio       = DIVIDE ( [Urinary Catheter Days], [Clinical Patient Days] )

Surgical Site Infections         = SUM ( FactQualityDaily[SurgicalSiteInfections] )
Eligible SSI Procedures          = SUM ( FactQualityDaily[EligibleProcedures] )
Surgical Site Infection Rate %   = DIVIDE ( [Surgical Site Infections], [Eligible SSI Procedures] )

Medication Errors                 = SUM ( FactQualityDaily[MedicationErrors] )
Medication Administrations        = SUM ( FactQualityDaily[MedicationAdministrations] )
Medication Errors per 1,000 Administrations = DIVIDE ( [Medication Errors] * 1000, [Medication Administrations] )
Medication Error Rate %           = DIVIDE ( [Medication Errors], [Medication Administrations] )

Sepsis Compliance Rate %          = DIVIDE ( [Compliant Sepsis Cases], [Eligible Sepsis Cases] )
Positive Patient Experience %     = DIVIDE ( [Positive Survey Responses], [Eligible Survey Answers] )
Survey Response Rate %            = DIVIDE ( [Survey Responses], [Survey Invitations] )
```

---

## 👷 Workforce & Labor

```dax
Opening Headcount = CALCULATE ( SUM ( FactOperationsDaily[EmployeeHeadcount] ),
                    REMOVEFILTERS ( DimDate ), DimDate[DateKey] = MIN ( DimDate[DateKey] ) )
Closing Headcount = CALCULATE ( SUM ( FactOperationsDaily[EmployeeHeadcount] ),
                    REMOVEFILTERS ( DimDate ), DimDate[DateKey] = MAX ( DimDate[DateKey] ) )
Average Headcount   = DIVIDE ( SUM ( FactOperationsDaily[EmployeeHeadcount] ), [Reporting Days] )
Closing FTE         = CALCULATE ( SUM ( FactOperationsDaily[ContractedFTE] ),
                    REMOVEFILTERS ( DimDate ), DimDate[DateKey] = MAX ( DimDate[DateKey] ) )
Headcount Change    = [Closing Headcount] - [Opening Headcount]
Headcount Growth %  = DIVIDE ( [Headcount Change], [Opening Headcount] )
```

Hours: `Scheduled Staff Hours`, `Regular Worked Hours`, `Overtime Hours`,
`Actual Worked Hours` (= regular + overtime), `Productive Nursing Hours`,
`Required/Filled/Unfilled Shifts`, `Overtime Rate %`, `Shift Fill Rate %`,
`Shift Shortage Rate %`, `Worked vs Scheduled Hours` / `Ratio %`,
`Nursing Hours per Patient Day`.

Labor cost decomposition (Operations dashboards folder):

```dax
Total Labor Cost      = SUM ( FactOperationsDaily[LaborCost] )
Agency Staff Cost     = SUM ( FactOperationsDaily[AgencyStaffCost] )
Overtime Labor Cost   = ( [Total Labor Cost] - [Agency Staff Cost] ) * [Overtime Rate %]
Regular Labor Cost    = [Total Labor Cost] - [Agency Staff Cost] - [Overtime Labor Cost]
```

Plus `Labor Cost per Worked Hour / per Hour (OT) / per Patient Day / per Encounter /
per Average Employee`, agency & overtime cost %, staffing budget & `Labor vs plan`,
and the "… card" K-formatters (`Total Labor Cost card`, `Agency Staff Cost card`, …).

---

## ⚕️ Surgery & Operating Room

```dax
Surgery Completion Rate %   = DIVIDE ( [Completed Surgeries], [Scheduled Surgeries] )
Surgery Cancellation Rate % = DIVIDE ( [Cancelled Surgeries], [Scheduled Surgeries] )
Surgical Profit             = [Surgical Revenue] - [Surgical Cost]
Surgical Profit Margin %    = DIVIDE ( [Surgical Profit], [Surgical Revenue] )
OR Utilization %            = DIVIDE ( [OR Occupied Minutes], [OR Available Minutes] )
OR Idle Rate %             = DIVIDE ( [OR Idle Minutes], [OR Available Minutes] )
First Case On-Time Start % = DIVIDE ( [First Cases On Time], [First Cases Scheduled] )
First Case Delay Rate %    = DIVIDE ( [First Cases Delayed], [First Cases Scheduled] )
Average OR Turnover Minutes = DIVIDE ( [OR Turnover Total Minutes], [OR Turnover Count] )
Revenue / Cost / Profit per Surgical Case
Average Daily / Monthly Surgeries
```

---

## 🛏️ Beds & Capacity

```dax
Bed Occupancy Rate %      = DIVIDE ( [Occupied Bed Hours], [In-Service Bed Hours] )
Unoccupied Bed Rate %     = DIVIDE ( [Unoccupied In-Service Bed Hours], [In-Service Bed Hours] )
Staffed Capacity Rate %   = DIVIDE ( [Staffed Bed Days], [Licensed Bed Days] )
In-Service Capacity Rate %= DIVIDE ( [In-Service Bed Days], [Licensed Bed Days] )
Average Licensed / Staffed / In-Service / Occupied Beds
Closing In-Service / Occupied / Available Beds   (period-end snapshots)
Closing Bed Occupancy %
Average Daily Census      = DIVIDE ( [Operations Patient Days], [Reporting Days] )
Bed Turnover Rate        = DIVIDE ( [Department Discharges], [Average In-Service Beds] )
Delayed Discharge Rate %  = DIVIDE ( [Delayed Discharges], [Eligible Delayed Discharges] )
Average Bed Turnaround Minutes
```

---

## 📦 Supply Chain

```dax
Opening / Closing / Average Inventory Value
Purchase Amount
Inventory Consumption Cost
Wastage Value / Expired Inventory Value / Near-Expiry Inventory Value
Inventory Value Movement / Growth %
Inventory Turnover = DIVIDE ( [Inventory Consumption Cost], [Average Inventory Value] )
                   * DIVIDE ( 365, [Reporting Days] )
Days Inventory on Hand
Stockout SKU Days / Monitored SKU Days / Available SKU Days
Stockout Rate % / Stock Availability Rate %
Medication Consumption Cost = CALCULATE ( [Inventory Consumption Cost],
                    KEEPFILTERS ( DimProductCategory[CategoryGroup] = "Pharmacy" ) )
Pharmacy Cost per Encounter / Consumption Cost % / Cost to Revenue %
```

Supplier performance:

```dax
Supplier On-Time Delivery %   = DIVIDE ( [Purchase Orders On Time], SUM ( FactSupplyChainDaily[EligibleDeliveryCount] ) )
Supplier Not-On-Time Delivery % = DIVIDE ( [Purchase Orders Not On Time], [Purchase Orders Due] )
Average Purchase Unit Price   = DIVIDE ( [Purchase Amount], [Purchase Orders Due] )
Average Standard Unit Price   = DIVIDE ( [Purchase Amount] - [Purchase Price Variance], [Purchase Orders Due] )
Purchase Price Variance %
Purchase Spend per Reporting Month
Pharmacy share of exposure     = DIVIDE ( CALCULATE ( [Near-Expiry Inventory Value],
                    KEEPFILTERS ( DimProductCategory[CategoryGroup] = "Pharmacy" ) ),
                    [Near-Expiry Inventory Value] )
```

---

## 📈 Period Comparisons (PY / PM / YTD / rolling)

Template used across the PY family — shift the selected window back 364 days:

```dax
Operating Revenue PY =
VAR S = MIN ( DimDate[DateKey] )
VAR E = MAX ( DimDate[DateKey] )
VAR Win = FILTER ( ALL ( DimDate ), DimDate[DateKey] >= S - 364 && DimDate[DateKey] <= E - 364 )
RETURN CALCULATE ( [Operating Revenue], REMOVEFILTERS ( DimDate ), Win )
```

PY/PM/YTD/QTD/Rolling-90D/Rolling-365D variants exist for: `Operating Revenue`,
`Net Patient Service Revenue`, `Operating Expenses`, `Operating Income`,
`Operating EBITDA Proxy`, `Labor and Benefits Expense`, `Total Encounters`,
`Inpatient Admissions`, `ED Visits`, `Patient Days`, `Total Labor Cost`,
`Overtime Hours`, `Completed Surgeries`, `Gross Patient Charges`, `Net Collections`,
`Average Length of Stay`, `Case Mix Index`, `Closing A/R`, `Closing Headcount`,
`Closing FTE`, `Closing Inventory Value`, `Near-Expiry Inventory Value`.

Deltas: `Operating Revenue YoY % / MoM % / YoY Variance`, `Operating Margin YoY PP`,
`LOS YoY Change`, `CMI YoY Change`, `Closing A/R YoY % / MoM %`,
`A/R Above 90 Days % PY / PM`, `Net Days in A/R PY`.

Display helpers: `Revenue YoY Display`, `Margin YoY Display`, `Denial YoY Display`,
`Income prior change`, `Margin prior change`, `Cases YoY label`.

---

## 🏆 Rankings & Contribution

```dax
Hospital Revenue Rank     = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Operating Revenue], , DESC, DENSE )
Hospital Profit Rank       = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Operating Income], , DESC, DENSE )
Hospital Margin Rank      = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Operating Margin %], , DESC, DENSE )
Hospital Denial Rate Rank = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Initial Denial Rate %], , ASC, DENSE )
Hospital A/R Days Rank    = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Net Days in A/R], , ASC, DENSE )
Hospital ED Wait Rank     = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Average Door-to-Provider Minutes], , ASC, DENSE )
Hospital Overtime Rank    = RANKX ( ALLSELECTED ( DimFacility[FacilityKey] ), [Overtime Rate %], , ASC, DENSE )
Hospital Surgery Volume Rank
Payer Revenue / Denial / A/R Rank
```

Contribution shares (`DIVIDE( measure, CALCULATE( measure, ALLSELECTED( entity dim ) ) )`):
`Product Category Inventory Contribution %`, `Hospital Revenue / Profit / Admission /
Denial Contribution %`, `Payer Revenue Mix %`, `Payer Denial / A/R Contribution %`.

---

## 🎯 Targets & Performance Status

| Target | Value |
|---|---|
| Initial Denial Rate Target | 5 % |
| Clean Claim Rate Target | 95 % |
| Net Collection Rate Target | 97 % |
| Net AR Days Target | 40 days |
| Aged AR (>90d) Target | 15 % |
| Bed Occupancy band | 75 % – 85 % |
| ED Door-to-Provider Target | 45 min |
| LWBS Rate Target | 2 % |
| Overtime Rate Target | 8 % |
| OR Utilization Target | 75 % |
| First Case On-Time Target | 85 % |
| Surgery Cancellation Target | 5 % |
| Supplier On-Time Delivery Target | 95 % |

Financial targets alias the budget: `Operating Revenue / Income / Margin / Expense Target`.

Status pattern (used for dashboard traffic-lights):

```dax
Denial Performance Status =
SWITCH ( TRUE (),
    ISBLANK ( [Initial Denial Rate %] ), "No Data",
    [Initial Denial Rate %] <= [Initial Denial Rate Target], "On Target",
    "Above Target" )
```

Statuses exist for: Denial, Collection, Clean Claim, AR Days, LWBS, Overtime,
ED Wait, OR Utilization, Cancellation, Supplier, Bed Occupancy (Low / Optimal / High),
Revenue, Income, Margin, and Expense. Paired `… Target Variance PP` / gap measures
give the point-point distance to target.

Watch-list counts: `Hospitals Below Revenue/Income Budget`, `Loss-Making Hospitals`,
`Hospitals Above Expense Budget / Denial Target / AR Days Target / Aged AR Target`,
`Hospitals With High Occupancy / Low Occupancy / High ED Wait / High LWBS /
High Overtime / Low OR Utilization / High Surgery Cancellation`,
`Hospitals Below Collection Target`, plus adverse-variance totals
(`Excess Initial Denied Claims`, `Excess Overtime Hours`, `Excess Aged AR Amount`,
`Total Adverse Revenue / Expense Variance`).

---

## 🔍 Reconciliation & Data-Quality Checks

Cross-domain consistency (should be ≈ 0 on clean data):

```dax
Revenue Reconciliation Difference   = [Net Patient Service Revenue] - [RCM Net Revenue]
Encounter Classification Difference = [Total Encounters] - [Total Ambulatory Encounters] - [Inpatient Admissions]
Patient Day Reconciliation Difference = [Clinical Patient Days] - [Operations Patient Days]
Labor Cost Reconciliation Difference = [Labor and Benefits Expense] - [Total Labor Cost]
AR Aging Reconciliation             = [Closing Billed A/R] - ( A/R buckets summed )
AR Balance Reconciliation           = [Closing A/R] - ([Closing Billed A/R] + [Unbilled A/R])
AR Continuity Difference            (opening today vs previous day's closing)
Headcount Continuity Difference
```

Violation counters (logic that can never legitimately happen):
`Bed Capacity Violation Count`, `Claim Denial Violation Count`,
`Clean Claim Violation Count`, `Appeal Violation Count`, `Readmission Violation Count`,
`Overtime Violation Count`, `Shift Fill Violation Count`, `OR Capacity Violation Count`,
`Stockout Violation Count`, `Supplier Delivery Violation Count`.

---

## 🖼️ Presentation & Dashboard Helpers

- **Scope labels:** `Selected Reporting Period / Region / Hospital / Department /
  Service Line / Payer`, `Dashboard scope`, `Period end label`, `Payer scope`.
- **Business-insight sentences:** `Executive Business Insight`,
  `Financial Business Insight`, `RCM Business Insight`.
- **Color-code measures** (hex returns for conditional formatting):
  `Revenue / Expense / Income Variance Color`, `Denial / Collection / AR / Occupancy /
  ED Wait / Overtime / OR Utilization / Cancellation / Supplier Performance Color`,
  `Denial highlight`, `Aging highlight`, `LWBS score color`,
  `Wait/Beds heat background & text`, `Staffing heat/text color`,
  `Delivery text color`, `Cancellation text color`.
- **KPI cards & captions:** the "… card" / "… display" / "… comparison" / "… caption"
  families plus `ED share caption`, `Beds occupied caption`, `Beds available caption`,
  `ED share caption`, `Labor by component`, `Staffing budget`, `Labor vs plan`.
- **Regional gap comparisons** (region vs network): `West wait gap`,
  `Northeast wait gap`, `Readmission / Falls / CLABSI / Survey regional gap`,
  `Highest regional overtime / cancellation`, `Lowest regional fill`,
  `Quality comparison heading`, `Overtime gap`, `OR gap`, `First start gap`,
  `Cancellation gap`, `Pharmacy share of exposure`, `Delivery gap`.

Also: `Patient NPSR (Encounters)` = `SUM(FactPatientDaily[NetPatientServiceRevenue])`
and `Referral Conversion %` = `DIVIDE(SUM(ReferralsConverted), SUM(ReferralsEligible))`.
