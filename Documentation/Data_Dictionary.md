# 📖 Data Dictionary

All tables load in **Import mode** from CSV files in `Dataset/`. The model is a
**star schema**: dimension tables feed daily-grain fact tables through surrogate keys.

**Grain & keys** — every fact row is one day × one facility (× one department /
GL account / payer / product category where noted).

| Key column | Links to |
|---|---|
| `DateKey` | `DimDate.DateKey` |
| `FacilityKey` | `DimFacility.FacilityKey` |
| `DepartmentKey` | `DimDepartment.DepartmentKey` |
| `GLAccountKey` | `DimGLAccount.GLAccountKey` |
| `PayerKey` | `DimPayer.PayerKey` |
| `ProductCategoryKey` | `DimProductCategory.ProductCategoryKey` |

---

## 🧭 Dimensions

### `DimDate`
Calendar / reporting-period dimension (15 columns).
| Column | Type | Description |
|---|---|---|
| DateKey | Int64 | Surrogate key (yyyymmdd) |
| Date | Date | Calendar date |
| Year / Quarter | Int64 | Period parts |
| MonthNumber / MonthName | Int64 / Text | Period parts |
| YearMonth | Date | First-of-month marker |
| YearMonthSort | Int64 | Sort key for the month |
| DayOfMonth / DayOfWeekNumber / DayName | Int / Int / Text | Period parts |
| ISOWeek | Int64 | ISO week number |
| IsWeekend | Logical | Weekend flag |
| FiscalYear / FiscalPeriod | Int64 | Fiscal calendar |

### `DimFacility`
| Column | Description |
|---|---|
| FacilityKey | Surrogate key |
| FacilityID / FacilityName | Hospital identifier & display name |
| City / StateCode / Region / Country | Geography |
| HospitalType | Hospital classification |
| LicensedBeds | Licensed bed count |
| BaselineStaffedBeds | Baseline staffed bed count |

### `DimDepartment`
| Column | Description |
|---|---|
| DepartmentKey | Surrogate key |
| DepartmentID / DepartmentName | Dept identifier & display name |
| FacilityKey | FK → DimFacility |
| ServiceLine | Clinical service line |
| DepartmentCategory | Department category |
| CostCenterCode | Cost-center mapping |

### `DimGLAccount`
| Column | Description |
|---|---|
| GLAccountKey | Surrogate key |
| GLAccountCode / GLAccountName | Chart-of-accounts identifier & name |
| AccountType | e.g. `Revenue`, `Expense` |
| PLGroup | P&L group — `Net patient revenue`, `Other operating revenue`, `Labor`, `Supplies`, `Pharmaceutical`, `Purchased Services`, `Administrative`, `Utilities`, `Maintenance`, `Depreciation`, `Other expenses` |
| VariableCostFlag | Logical — whether the account is a variable cost |

### `DimPayer`
| Column | Description |
|---|---|
| PayerKey | Surrogate key |
| PayerName / PayerCategory | Payer display name & category (commercial, Medicare, Medicaid, self-pay, …) |

### `DimProductCategory`
| Column | Description |
|---|---|
| ProductCategoryKey | Surrogate key |
| ProductCategory / CategoryGroup | Category display name & group (e.g. `Pharmacy`) |

---

## 📊 Fact Tables

### `FactFinanceDaily`
Daily actual vs budget amounts at the GL-account level.
| Column | Description |
|---|---|
| DateKey / FacilityKey / DepartmentKey / GLAccountKey | FKs |
| ActualAmount | Actual P&L amount (± signed) |
| BudgetAmount | Budgeted amount |
| DebitAmount / CreditAmount | Debit / credit side |

### `FactOperationsDaily`
Daily beds, workforce, and surgical/OR operations (34 columns).
| Column | Description |
|---|---|
| DateKey / FacilityKey / DepartmentKey | FKs |
| LicensedBeds / StaffedBeds / OccupiedBeds / AvailableBeds | Bed counts |
| InServiceBedHours / OccupiedBedHours | Bed-hours |
| PatientDays | Inpatient days |
| BedTurnaroundMinutes / BedTurnaroundCount | Bed turnover timing |
| DelayedDischarges / EligibleDischarges | Delayed discharges |
| EmployeeHeadcount / ContractedFTE | Workforce |
| ScheduledStaffHours / RegularHours / OvertimeHours | Staff hours |
| ProductiveNursingHours | Nursing hours |
| LaborCost / AgencyStaffCost | Labor cost |
| RequiredShifts / FilledShifts | Shift coverage |
| ScheduledSurgeries / CompletedSurgeries / CancelledSurgeries | Surgical volumes |
| ORAvailableMinutes / ORUtilizedMinutes | OR availability |
| FirstCaseCount / OnTimeFirstCases | First-case punctuality |
| ORTurnoverMinutes / ORTurnoverCount | OR turnover |
| SurgicalRevenue / SurgicalCost | Surgical P&L |

### `FactPatientDaily`
Daily patient flow, clinical, and gross-charge detail (26 columns).
| Column | Description |
|---|---|
| DateKey / FacilityKey / DepartmentKey / PayerKey | FKs |
| EncounterCount | Total encounters |
| InpatientAdmissions / OutpatientVisits / EDVisits / ObservationVisits / DischargeCount | Volumes |
| EligibleLOSDischarges / TotalLengthOfStayDays | LOS |
| ScheduledAppointments / NoShowAppointments | Appointments |
| EDAdmittedCount / LWBSCount | ED outcomes |
| TotalEDWaitMinutes / EDWaitEligibleCount | ED wait time |
| TotalBoardingMinutes / BoardedPatientCount | ED boarding |
| DRGWeightSum / CMIEligibleDischarges | Case-mix |
| GrossInpatientCharges / GrossEDCharges / GrossOtherOutpatientCharges | Gross charges |
| NetPatientServiceRevenue | NPSR |

### `FactQualityDaily`
Daily clinical-quality and patient-experience measures (22 columns).
| Column | Description |
|---|---|
| DateKey / FacilityKey / DepartmentKey | FKs |
| EligibleReadmissionDischarges / ReadmissionCount | 30-day readmissions |
| InpatientDeaths / EligibleMortalityDischarges | Mortality |
| PatientFalls / PatientDays | Falls |
| CLABSIEvents / CentralLineDays | CLABSI |
| CAUTIEvents / CatheterDays | CAUTI |
| SurgicalSiteInfections / EligibleProcedures | SSI |
| MedicationErrors / MedicationAdministrations | Medication safety |
| SepsisEligibleCases / SepsisCompliantCases | Sepsis bundle |
| SurveyInvitations / SurveyResponses / TopBoxResponses / EligibleSurveyAnswers | Patient experience |

### `FactRevenueCycleDaily`
Daily revenue-cycle (RCM) and A/R detail (30 columns).
| Column | Description |
|---|---|
| DateKey / FacilityKey / PayerKey | FKs |
| GrossCharges | Gross charges |
| SubmittedClaimCount / AdjudicatedClaimCount / DeniedClaimCount / DeniedAmount | Claims |
| CleanClaimCount / CleanClaimEligibleCount | Clean claims |
| AllowedAmount | Allowed (net) revenue |
| InsurancePayments / PatientPayments | Collections |
| ContractualAdjustments / DenialWriteOffAmount / DenialRecoveryAmount | Adjustments |
| ResolvedAppealCount / SuccessfulAppealCount | Appeals |
| MaturedCollectibleAmount / MaturedCohortCollections | Matured cohort |
| OpeningAR / OutstandingAR / BilledAR / UnbilledAR | A/R balances |
| AR_0_30 / AR_31_60 / AR_61_90 / AR_91_120 / AR_120_Plus | A/R aging buckets |
| DNFBBalance | DNFB balance |

### `FactSupplyChainDaily`
Daily inventory, purchasing, and supplier-performance detail (16 columns).
| Column | Description |
|---|---|
| DateKey / FacilityKey / ProductCategoryKey | FKs |
| OpeningInventoryValue / ClosingInventoryValue | Inventory value |
| PurchaseAmount / ConsumptionCost / WastageValue / ExpiredInventoryValue | Purchasing & usage |
| NearExpiryInventoryValue | Near-expiry value |
| EligibleSKUDays / StockoutSKUDays | Stock availability |
| PurchaseOrderCount / EligibleDeliveryCount / OnTimeDeliveryCount | PO & delivery |
| PurchasePriceVariance | PPV |

---

## 🔐 Security

### `SecurityUserFacility`
Row-level-security bridge — maps users to the facilities they can see.
| Column | Description |
|---|---|
| UserEmail | Security principal (maps to the logged-in user in the Power BI service) |
| FacilityKey | FK → DimFacility |
| Role | Access role |
| IsActive | Logical — active access |

---

## 🧮 Calculated Tables

### `Measurs Table`
Houses all 596 DAX measures. See [DAX_Measures.md](DAX_Measures.md).

### `IncomeStatement`, `IncomeBridge`, `LaborComponent`
Helper/calculation tables used for P&L statement visuals, income-bridge (waterfall)
charts, and labor-component decomposition.

### `DateTableTemplate_…`, `LocalDateTable_…` (×2)
Marked / local date tables supporting time-intelligence comparisons.
