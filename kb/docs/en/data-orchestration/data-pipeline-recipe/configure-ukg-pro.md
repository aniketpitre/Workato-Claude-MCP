---
url: >-
  https://docs.workato.com/en/data-orchestration/data-pipeline-recipe/configure-ukg-pro.md
description: >-
  Set up UKG Pro as a data pipeline source to extract and sync employee,
  payroll, benefits, and company configuration data to your destination.
---

# Configure UKG Pro as a data pipeline source

Set up UKG Pro as a data pipeline source to extract and sync employee, payroll, benefits, and company configuration data to your destination.

Use this guide to grant a UKG Pro service account the required permissions, connect UKG Pro as a data pipeline source, configure the pipeline, and understand the supported objects, sync modes, schema handling, and limitations.

## Features supported

The following features are supported when you use UKG Pro as a pipeline source:

- **Cloud connectivity**: Connects to the UKG Pro REST API over HTTPS. UKG Pro pipelines don't support on-prem groups.
- **Object-level selection**: Select the objects you plan to sync when you configure the pipeline.
- **Sync modes**: Supports full sync for all objects and incremental sync for objects that UKG Pro can filter by date. Refer to [Sync modes](#sync-modes) for more information.
- **Lookback window**: Re-reads recent payroll data on every incremental sync to capture corrections. Refer to [Incremental sync](#incremental-sync) for more information.
- **Delete tracking**: Marks records deleted in UKG Pro as deleted in your destination on the next full sync. Refer to [Delete tracking](#delete-tracking) for more information.
- **Schema drift detection and handling**: Detect and apply schema changes automatically with **Auto-sync new fields**, or keep the schema fixed with **Block new fields**.
- **Field-level data protection**: Hash or replicate sensitive fields as is before the data reaches your destination.
- **Configurable sync frequency**: Schedule syncs on a time-based interval or with a cron expression. The minimum supported interval is 15 minutes.

## Prerequisites

Connecting UKG Pro as a data pipeline source requires:

- A UKG Pro service account with the **View** role on the web services for the objects you plan to sync. Refer to [Required web service permissions](#required-web-service-permissions) for more information.
- Your tenant's API URL and Customer API key. Refer to the [UKG Pro connector prerequisites](/en/connectors/ukg-pro-rest#prerequisites) for steps to create a service account and find these values.

> **REQUIRED PERMISSIONS**
> 
> Grant the **View** role only. Data pipelines don't require **Add**, **Edit**, or **Delete** access.

### Required web service permissions

Grant the service account the **View** role on the following web services in **System Configuration > Security > Service Account Administration**:

| UKG Pro web service | Objects |
| --- | --- |
| **Company Configuration Integration** | Required for every connection. Also grants access to the objects in [Company configuration](#company-configuration), except `Deductions` |
| **Personnel Integration** | The objects in [Employee and personnel](#employee-and-personnel), [Benefits and deductions](#benefits-and-deductions), and [International employees](#international-employees), except `PtoPlans` |
| **PTO Plan Integration** | `PtoPlans` |
| **Employee Direct Deposit** | `DirectDeposit` |
| **Payroll Integration** | The objects in [Payroll](#payroll), except `DirectDeposit` |

`EmpDeductions`, `OpenEnrollmentEmpDeductions`, and `OpenEnrollmentDepDeductions` also read the `Deductions` object to list your deduction codes. UKG doesn't publish which web service grants access to `Deductions`. Contact UKG support if syncs of these objects or `Deductions` fail with a permission error.

## Supported connection types

UKG Pro data pipelines support basic authentication:

- **Basic authentication**: Authenticates with the username and password of a UKG Pro service account, plus your tenant's Customer API key.

## Connect to UKG Pro

Connect to UKG Pro

Complete the following steps to connect to UKG Pro:

1. Select **Create > Connection** or press C twice.
   
2. Search for `UKG Pro` and select it as your app.
   
3. Enter a name in the **Connection name** field.
   
4. Use the **Location** drop-down menu to select the project where you plan to store the connection.
   
5. Use the **Authentication type** drop-down menu to select **Basic authentication**.
   
6. Enter the username of your UKG Pro service account in the **Username** field.
   
7. Enter the password of your UKG Pro service account in the **Password** field.
   
8. Copy the web services host of your UKG Pro tenant from the **System Configuration > Web Services** page in UKG Pro, and enter it in the **API URL** field. For example, enter `service.ultipro.com`.
   
   > **USE THE WEB SERVICES HOST**
   > 
   > Don't enter the host you use to sign in to UKG Pro. The connection fails because the sign-in host redirects API requests to a login page.
   
9. Enter your tenant's Customer API key in the **Customer API key** field.
   
10. Optional. Enter your partner name in the **Partner's name** field and your customer's organization name in the **Partner's customer name** field. UKG uses these values to identify your API traffic. Enter both fields or neither. Workato sends `Workato` as the partner ID if you leave either field blank.
    
11. Optional. Expand **Advanced settings** to add custom headers to every request. Workato ignores custom headers that would replace a header it sets, such as `Authorization`.
    
12. Select **Connect** to verify and save the connection. Workato displays a success message when the connection is established.
    

## Configure the pipeline

Complete the following steps to configure UKG Pro as your data pipeline source:

1. Select **Create > Data pipeline** or press C+I.
   
2. Enter a name for the data pipeline in the **Data pipeline name** field.
   
   ![Data pipeline setup](/assets/set-up-pipeline.Cxx6hIk2.png)_Data pipeline setup_
   
3. Use the **Location** drop-down menu to select the project where you plan to store the data pipeline.
   
4. Click **Start building**.
   
5. Click the **Extract new/updated records from source app** trigger. This trigger defines how the pipeline retrieves data from UKG Pro.
   
   ![Configure the Extract new/updated records from source app trigger](/assets/choose-source-app.B2OOUpgY.png)_Configure the Extract new/updated records from source app trigger_
   
6. Use the **Your Connected Source Apps** drop-down menu to select **UKG Pro**.
   
7. Choose the UKG Pro connection you plan to use for this pipeline. Alternatively, click **\+ New connection** to create a new connection.
   
8. Click **Add object** to open the **Add new objects** panel.
   
   ![Add objects](/assets/add-objects-ukg.CgZfhTJT.png)_Add objects_
   
9. Search or browse the list of available UKG Pro objects.
   
10. Select the objects you plan to sync.
    
    > **FULL SYNC FOR OBJECTS WITHOUT A CHANGE FILTER**
    > 
    > Objects that UKG Pro can't filter by date support full sync only. Refer to [Supported objects](#supported-objects) for each object's sync modes.
    
11. Click **Add**.
    
12. Review and customize the schema for each selected object. The pipeline automatically fetches an object's schema when you select it. This ensures the destination matches the source.
    
    Expand an object to view associated fields. Keep all fields selected to extract all available data, or deselect specific fields to exclude them from data extraction and schema replication.
    
13. Optional. Configure field-level data protection by expanding an object and choosing how to handle each field:
    
    - **Replicate as is**: Data values at the source replicate identically to the destination.
    - **Hash**: Hash sensitive data values in the field before syncing to your destination.
    
    Workato recommends hashing personally identifiable information (PII) and other sensitive fields. Refer to [Sensitive data handling](#sensitive-data-handling) for a list of fields that commonly contain PII.
    
14. Click **Add object** again to add more objects. Repeat this step to include additional UKG Pro objects in your pipeline.
    
15. Optional. Enter the number of days that incremental syncs of payroll objects re-read in the **Lookback window** field. Leave the default of `21`, or enter a value up to `90`. Workato recommends a value that covers your last two to three pay periods, such as `90` if you pay employees monthly.
    
16. Use the **Choose how to handle schema changes** drop-down menu to select a schema drift handling option:
    
    - **Auto-sync new fields**: Automatically detects and syncs new fields added in the source.
    - **Block new fields**: Keeps the schema fixed after the pipeline starts. You must add new fields manually. This option may cause the destination to fall out of sync if the source schema updates.
    
    Refer to [Schema replication and schema drift management](/en/data-orchestration/data-pipeline-recipe/concepts#schema-drift) for more information.
    
    Workato recommends **Auto-sync new fields** because the `UserDefinedFields` columns change when you add or rename user-defined fields in UKG Pro.
    
17. Optional. Enter a value in the **Concurrency limit** field to cap the number of concurrent operations. Leave the field blank to use the default quota set by Workato. UKG Pro pipelines extract `2` objects at a time regardless of the value you enter here.
    
18. Choose either a standard time-based schedule or define a custom cron expression in the **Frequency** field. This determines how often the pipeline syncs data from UKG Pro to the destination.
    
    **Time-based schedule**
    
    1. Select the **Time unit**, such as **Minutes**, **Hours**, or **Days**.
       
    2. Specify the sync interval in the **Trigger every** field.
       
       For example, the pipeline syncs every 6 hours if you select **Hours** as the **Time unit** and enter `6` in the **Trigger every** field.
       
       The minimum interval you can set is 15 minutes.
       
    3. Select a start date for the historical data sync in the **When first started, this pipeline should pick up records from** field. This defines the earliest date from which the pipeline extracts records. The pipeline picks up all available records from the source if you leave this field blank.
       
       You can't change this value after you run the pipeline.
       
    4. Click **Save** to save your progress before you [configure your data pipeline destination](/en/data-orchestration/data-pipeline-recipe/configure-pipeline-destinations#configure‒how‒data‒is‒loaded‒in‒the‒workato‒data‒pipeline).
       
    
    **Cron-based scheduling**
    
    1. Use the **Time unit** drop-down menu to select **Custom schedule**.
       
    2. Enter an expression in the **Cron expression** field using the format:
       
       ```text
       [minute] [hour] [day of month] [month] [day of week]
       ```
       
       The minimum interval for cron schedules is 15 minutes.
       
       For example, enter the following expression to sync every day at 8:00 AM UTC:
       
       ```text
       0 8 * * *
       ```
       
    3. Optional. Select a **Timezone** for the cron expression. Leave blank to use `Etc/UTC`.
       
    4. Select a start date for the historical data sync in the **When first started, this pipeline should pick up records from** field. This defines the earliest date from which the pipeline extracts records. The pipeline picks up all available records from the source if you leave this field blank.
       
       You can't change this value after you run the pipeline.
       
    5. Click **Save** to save your progress before you [configure your data pipeline destination](/en/data-orchestration/data-pipeline-recipe/configure-pipeline-destinations#configure‒how‒data‒is‒loaded‒in‒the‒workato‒data‒pipeline).
       
    
    > **HISTORICAL START DATE**
    > 
    > The historical start date applies only to `PersonDetails`, `EmploymentDetails`, `EmployeeContractDetails`, `EmployeePayDeductionElements`, `EmployeeGlobalBanks`, and `DirectDeposit`. All other objects extract all available records.
    

## Supported objects

Each object syncs as a separate table in your destination. The **Add new objects** panel lists objects by readable labels, such as **Person details** for `PersonDetails`. Objects for features your tenant doesn't use, such as open enrollment, sync as empty tables. The **Delete tracking** column describes incremental sync for objects that support it. Refer to [Delete tracking](#delete-tracking) for how these objects track deletes in full sync.

### Employee and personnel

| Object | Sync modes | Delete tracking |
| --- | --- | --- |
| `PersonDetails` | Full sync, incremental | No |
| `EmploymentDetails` | Full sync, incremental | No |
| `EmployeeEmploymentDetails` | Full sync | Yes |
| `CompensationDetails` | Full sync | Yes |
| `EmployeeJobHistoryDetails` | Full sync | Yes |
| `EmployeeSupervisorDetails` | Full sync | Yes |
| `PositionReport` | Full sync | Yes |
| `EmployeeContractDetails` | Full sync, incremental | No |
| `EmployeeDemographicDetails` | Full sync | Yes |
| `EmployeeEducation` | Full sync | Yes |
| `EmployeeExtendedElements` | Full sync | Yes |
| `EmployeeCobraDetails` | Full sync | Yes |
| `EmplMultipleJobs` | Full sync | Yes |
| `EmplMultiplePositions` | Full sync | Yes |
| `EmployeeMultiPhoneNumbers` | Full sync | Yes |
| `Contacts` | Full sync | Yes |
| `NationalDocuments` | Full sync | Yes |
| `UserDefinedFields` | Full sync | Yes |
| `UserProfileDetails` | Full sync | Yes |
| `UserPreferences` | Full sync | Yes |

### Benefits and deductions

`OpenEnrollmentEmpDeductions` and `OpenEnrollmentDepDeductions` contain data only if your company runs open enrollment in UKG Pro:

| Object | Sync modes | Delete tracking |
| --- | --- | --- |
| `EmpDeductions` | Full sync | Yes |
| `DepDeductions` | Full sync | Yes |
| `EmployeePayDeductionElements` | Full sync, incremental | No |
| `OpenEnrollmentEmpDeductions` | Full sync | No |
| `OpenEnrollmentDepDeductions` | Full sync | No |
| `PtoPlans` | Full sync | Yes |

### International employees

These objects contain data only if your tenant has employees in more than one country:

| Object | Sync modes | Delete tracking |
| --- | --- | --- |
| `EmployeeGlobalBanks` | Full sync, incremental | No |
| `EmpGlobalLocalizationElements` | Full sync | Yes |
| `InternationalEmployees` | Full sync | Yes |

### Payroll

`PayDetailsReport` syncs one row for each pay statement. The five `PayDetailsReport` child objects sync one row for each earning, deduction, tax, accrual, and net pay line on those statements. Refer to [Pay details child objects](#pay-details-child-objects) for how to join them to the parent:

| Object | Sync modes | Delete tracking |
| --- | --- | --- |
| `DirectDeposit` | Full sync, incremental | Yes (soft) |
| `PayrollDeductionsHistory` | Full sync, incremental | No |
| `PayRegister` | Full sync, incremental | No |
| `PayGroupPayPeriods` | Full sync, incremental | No |
| `EarningsHistoryBaseElements` | Full sync, incremental | No |
| `GeneralLedger` | Full sync | Yes |
| `PayDetailsReport` | Full sync, incremental | No |
| `PayDetailsReportEarnings` | Full sync | No |
| `PayDetailsReportDeductions` | Full sync, incremental | No |
| `PayDetailsReportTaxes` | Full sync, incremental | No |
| `PayDetailsReportAccruals` | Full sync, incremental | No |
| `PayDetailsReportNetPay` | Full sync | No |

### Company configuration

| Object | Sync modes | Delete tracking |
| --- | --- | --- |
| `CompanyDetails` | Full sync | Yes |
| `OrgLevels` | Full sync | Yes |
| `OrgReportingCategory` | Full sync | Yes |
| `Jobs` | Full sync | Yes |
| `JobGroup` | Full sync | Yes |
| `Positions` | Full sync | Yes |
| `Locations` | Full sync | Yes |
| `ShiftCodes` | Full sync | Yes |
| `TaxGroups` | Full sync | Yes |
| `EarningsConfig` | Full sync | Yes |
| `Deductions` | Full sync | Yes |
| `InsuranceRate` | Full sync | Yes |
| `OptionRate` | Full sync | Yes |
| `CodeTables` | Full sync | Yes |
| `code_tables.<table>` | Full sync | Yes |

Refer to [Code tables](#code-tables) for the difference between `CodeTables` and the `code_tables.<table>` objects.

## Sync modes

UKG Pro data pipelines support full sync and incremental sync. You configure the sync mode for each object when you add it to your pipeline.

### Full sync

A full sync reads all available records for the selected object. Workato updates objects with a primary key by that key and marks records the sync doesn't read as deleted. Workato replaces the destination table on every full sync for objects without a primary key: `PayDetailsReportEarnings`, `PayDetailsReportNetPay`, `OpenEnrollmentEmpDeductions`, and `OpenEnrollmentDepDeductions`.

### Incremental sync

An incremental sync extracts only records that changed since the last successful run. Incremental-capable objects use one of the following methods:

- **Change timestamp**: `PersonDetails`, `EmploymentDetails`, `DirectDeposit`, `EmployeePayDeductionElements`, `EmployeeGlobalBanks`, and `EmployeeContractDetails` read records created or changed since the previous sync.
- **Lookback window**: Payroll objects can't filter by change date, so each sync re-reads records from the end of the previous sync minus the number of days in the **Lookback window** field. This captures corrections to recent pay periods. The first incremental sync reads the full history.

### Delete tracking

UKG Pro doesn't return deleted records through the API. Terminations and other employment changes update a record's status fields, and the record stays in UKG Pro. Workato compares full syncs to infer deletions. Refer to [Delete tracking](/en/data-orchestration/data-pipeline-recipe/concepts#delete-tracking) for more information about destination-inferred delete tracking.

Delete tracking depends on the object and the sync mode:

- **Full-sync-only objects**: Workato marks records that no longer appear in UKG Pro as deleted in your destination on the next full sync. `PayDetailsReportEarnings`, `PayDetailsReportNetPay`, `OpenEnrollmentEmpDeductions`, and `OpenEnrollmentDepDeductions` don't have a primary key, so Workato replaces their destination tables on every sync and doesn't mark records as deleted.
- **Incremental-capable objects in incremental sync**: Workato doesn't detect deletions because an incremental sync only reads changed records.
- **Incremental-capable objects in full sync**: Workato marks records that the full sync doesn't read as deleted in your destination. Records last changed before the historical start date don't sync.
- **`DirectDeposit`**: **Yes (soft)** means UKG Pro keeps inactive accounts and flags them with the `accountIsInactive` field. Workato marks these accounts as deleted in your destination on every sync.

## Schema and data type handling

The following considerations apply to schema and data types when you sync data from UKG Pro:

### Employment objects

`EmploymentDetails` and `EmployeeEmploymentDetails` come from two UKG Pro endpoints with different field sets. `EmployeeEmploymentDetails` adds compensation and role fields, such as `annualSalary`, `hourlyPayRate`, and `isSupervisor`. Sync both objects if you need these fields alongside the incremental updates that `EmploymentDetails` supports.

### Pay details child objects

Each `PayDetailsReport` child object includes the parent pay statement's key in the `parent.employeeIdentifier.employeeIdentifier`, `parent.payIdentifier`, and `parent.document` columns. Join these to the matching columns in `PayDetailsReport` to rebuild a pay statement.

### User-defined fields

`UserDefinedFields` syncs each of UKG Pro's numbered user-defined field slots, such as `personnelUserDefinedFields.personnelUDField01`, as a JSON column with the field label and value. It also adds a `udf.<label>` column for each label your tenant defines, so the schema changes when you add or rename user-defined fields.

### Code tables

Code tables map codes to descriptions, such as marital status or employee type. You can sync them two ways:

- **`CodeTables`**: Syncs every code table in your tenant to one destination table with `tableName`, `code`, and `description` columns.
- **`code_tables.<table>`**: Syncs one code table to its own destination table with the same columns, such as `code_tables.MaritalStatus`. The object list includes one of these objects for each code table in your tenant.

### Timestamps

UKG Pro returns date and time values in your tenant's local time, not UTC. Workato stores them as timestamps without a time zone.

### Nested fields

Workato syncs JSON fields to the destination's native JSON type, such as `VARIANT` in Snowflake. Workato serializes JSON fields as strings if the destination doesn't support a native JSON type.

## Sensitive data handling

UKG Pro objects can contain PII and financial data, including Social Security numbers, bank account numbers, and compensation. Workato syncs these values as UKG Pro returns them. The following objects commonly contain sensitive fields:

| Object | Sensitive fields |
| --- | --- |
| `PersonDetails` | `ssn`, `previousSSN`, `nationalId`, `i9AlienNumber`, `dateOfBirth`, `firstName`, `lastName`, `emailAddress`, `homePhone`, `addressLine1`, `addressLine2`, `gender`, `ethnicIDCode`, `maritalStatusCode` |
| `EmployeeDemographicDetails` | `ssn`, `previousSSN`, `dateOfBirth`, `firstName`, `lastName`, `emailAddress`, `homePhone`, `cellPhoneNumber`, `addressLine1`, `addressLine2`, `gender`, `ethnicIdCode` |
| `Contacts` | `ssn`, `nationalId`, `healthCareId`, `dateOfBirth`, `firstName`, `lastName`, `emailAddress`, `homePhoneNumber`, `addressLine1`, `addressLine2` |
| `NationalDocuments` | `nationalDocumentNumber` |
| `InternationalEmployees` | `nationalId`, `oldNationalId` |
| `CompensationDetails` | `annualSalary`, `hourlyPayRate`, `weeklyPayRate`, `performanceReviewRating` |
| `EmployeeEmploymentDetails` | `annualSalary`, `hourlyPayRate` |
| `EmployeeJobHistoryDetails` | `annualSalary`, `hourlyPayRate`, `weeklyPayRate` |
| `DirectDeposit` | `account`, `employeeBankRoutingNumber`, `foreignAccountNumber` |
| `EmployeeGlobalBanks` | `bankAccountNumber`, `iban`, `swiftCode`, `beneficiaryName` |
| `PayDetailsReport` | `ssn`, `fullName`, `addressLine1`, `addressLine2`, `grossWagesCurrent`, `netPayCurrent`, `payRate` |
| `PayDetailsReportNetPay` | `accountNumber` |
| `PayRegister` | `ssn`, `nameFirst`, `nameLast`, `annualSalary`, `hourlyPayRate`, `checkAmount`, `netAmount` |

Pay rate fields also appear in `EmplMultipleJobs`, `EmplMultiplePositions`, `EarningsHistoryBaseElements`, and `PayDetailsReportEarnings`. `UserDefinedFields` can also contain PII or other sensitive data, depending on what your tenant stores in user-defined fields.

Use the **Hash** option in field-level data protection during pipeline configuration to protect PII before it reaches your destination. Refer to the [Configure the pipeline](#configure-the-pipeline) steps for more information.

## Limitations

The following limitations apply when you use UKG Pro as a data pipeline source:

### Long full syncs for payroll objects

A full sync of a payroll or open enrollment object reads every pay period in UKG Pro, regardless of the historical start date. Full syncs of `PayrollDeductionsHistory` and `EarningsHistoryBaseElements` can take several hours for tenants with years of payroll history.

`PayDetailsReportEarnings` and `PayDetailsReportNetPay` support full sync only, so every sync of these objects reads every pay statement. Set a longer sync interval if these syncs run longer than your schedule.

### Payroll corrections outside the lookback window

Incremental syncs don't capture corrections to pay periods older than the **Lookback window**, such as year-end adjustments. Run a full sync of the affected object, or increase the **Lookback window** if you regularly correct older pay periods.

### Records with a future pay date

`PayDetailsReport` and its child objects skip pay statements with a pay date later than the start of the sync, such as checks processed ahead of their pay date. Incremental syncs of `PayrollDeductionsHistory`, `PayRegister`, and `EarningsHistoryBaseElements` also skip records with a later pay date. Workato compares pay dates to the sync start time in UTC, not your tenant's local time. These records sync on the first sync after their pay date passes.

### Records created during an incremental sync

An incremental sync of a change timestamp object can skip a record created in UKG Pro during the sync, because the new record shifts the page boundaries. A skipped record syncs on its next change or on the next full sync.

### Code table sync fails when one table fails

The `CodeTables` sync fails if UKG Pro returns a server error for any code table in your tenant, because a partial sync would mark the rows of the missing table as deleted. Select the individual `code_tables.<table>` objects you need instead if one of your code tables consistently fails.

### Minimum sync frequency

The minimum supported sync interval is 15 minutes.
