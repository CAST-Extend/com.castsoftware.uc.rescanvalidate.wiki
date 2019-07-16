Welcome to the com.castsoftware.uc.rescanvalidate wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)  
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RN)
- [Version](#VR)

## **Introduction**

The Validation Extention executes page displays the results for the application having been run automatically as part of the after_snapshot extentions. The detail of the validation check results and actions are shown and explained below. Once the validation results have been reviewed the "Delivery advice (by Consultant) can be selected "Ready for Delivery" or "Rework Required", adding in comments if required and pressing the "Generate email summary of probes" button to email a summary of the check results.


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used compulsorily for every application which will be scanned through CAST AIP.  


<a name="AIPcompatibility"></a>
## CAST AIP compatibility

This extension is tested on 8.3.x

<a name="SupportedDBMS"></a>
## Supported DBMS servers
This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |   

 
<a name="Configuration"></a>
## Configuration instructions
Extension should be downloaded and installed as per standard documentation mentioned here :
https://doc.castsoftware.com/display/EXTEND/Extending+CAST+AIP

<a name="Operation"></a>
## Operation instructions
Source preparation and analysis configuration instructions
FP supported license key to be used

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers)

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook. Result of each schema will be delegated to each sheet.

**Focus of this Extension is:** <br/>
* Check 1: Validation of Technology wise LOC: Compares the LOC delta between current and previous snapshots

Red >30% Increment LOC Red >20% Decrement LOC Green – all other cases

* Check 2: Database server name change: This check compares the instance names of the current and previous database extractions

Red - at least one of the server names has changes Green - No changes in any of the server names

* Check 3: Validation of Added & Removed Technology: Identifies where technologies have been either added or removed between the current and previous snapshots

Red – One or more technologies have been either added or removed Green – No technologies either added or removed

* Check 4: Technology wise LOC – No Change: Identifies where CAST dashboard is showing no change in total LOC count between current and previous snapshots

Red - LOC count has not changed Green – LOC has changed

* Check 5: Validation of New Dynamic Links: This check compares the total number of DLMs against the number of new and un-reviewed DLMs.

Red >= 10% new DLM Amber >= 1% and < 10% of new DLM compared to total DLM Green < 1% new DLMs compared to total DLM The "Validation Report" page shown below details the dynamic links with the option to filter the view by pressing the "Apply Filter" button. Pressing the Microsoft Excel icon exports the DLM details into an Excel document. Each Dynamic Link in this report is associated with one of the below 3 statuses:

'Valid - Not Reviewed': This means the Dynamic Link is new and review is pending 'Valid - Reviewed': This means the Dynamic Link has been reviewed and marked as a valid link 'Invalid - Reviewed': This means the Dynamic Link has been reviewed and marked as an Invalid link

* Check 6: Validation of Analysis code vs dashboard code: This check compares the object types on the local schema against the central schema.

Red >= 10 object types have more than 2% difference in count Amber >= 5 and < 10 object types have more than 2% difference in count Green < 5 object types have > 2% difference in count

* Check 7: Added & deleted objects: This check identifies objects dropped and recreated.

Red >= 25% added/deleted objects Amber >= 15 and < 25% added/deleted objects Green < 15% added/deleted objects The "Validation Report" page shown below details the added, deleted, and common objects.

* Check 8: Validation Diagnostics Stability: This check looks at the change in diagnostic rules between snapshots.

Red >= 10 rules have more than 20% increase/decrease Amber >= 5 and < 10 rules have more than 20% increase/decrease Green <5 rules have more than 20% increase/decrease

The "Validation Report" page shown below details the previous, current and percentage difference value for various diagnostic metrics in the "Diag Validation" section and quantity metrics in the "Other Information" section. The "Regenerate for select version" button will refresh the page's data based on the "Current Version" and "Previous Version" snapshot names selected.

* Check 9: ** Check 9.1: Dropped and recreated functions points: This check identifies function points which have been deleted and then added.

Red >= 5% added/deleted functions Amber >= 2% and < 5% added/deleted functions Green < 2% added/deleted functions

The "Validation Report" page shown below details functions which have been added and dropped.

* Check 10: Health Factor Score Evolution: This check looks at the change in health factor score between current and previous snapshots.

Red - More than or equal to 5% difference Green - Less than 5% difference

* Check 10.1: Changeability Check 
* 10.2: Performance Check 
* 10.3: Robustness Check 
* 10.4: Security Check 
* 10.5: TQI Check 
* 10.6: Transferability

* Check 11: Reduction of empty TwRI: This check compares the number of the number of transactions between current and previous snapshots. This Check is calculated based on 3 health factors robustness, security and efficiency

Red - Number of current transactions is less than transactions in the previous version Green - Number of Transactions in previous version is less than or equal to number of transactions in the current version

* Check 12: 
* Smell Test Check 12.1: Artifact Coverage: This check looks at how many artifacts are associated to a transaction and percentage against total number of artifacts present. The technology artifacts taken into consideration are:

Progress Program Cobol Program C++ Class VB.NET Class ColdFusion Fuse Action VB MDI Form SHELL Program, ColdFusion Template C/C++ File C# Class, Java Class VB Module Power Center Session

RAG Column will show the following colours for current and previous when:

Red <= 30% Number of artifacts Amber >30% AND =< 50% Number of artifacts Green >50% Number of artifacts White - No results available. The query is completely re-written which includes the coverage like

objects participating in a transaction, parents of objects participating in a transaction, callees of objects participating in a transaction--level1, callees of objects participating in a transaction--level2, parents of callees of objects participating in a transaction--level1, parents of callees of objects participating in a transaction--level2, remaining child objects of the parent of the paticipating object of a transaction, remaining child objects of the parents of callees of objects participating in a transaction--level1, remaining child objects of the parents of callees of objects participating in a transaction--level2

* Check 12.2: Empty Transaction Ratio: This check compares empty transactions and calculate ratio with total number of transactions. (Empty Transaction is an entry that does not reach any of the defined end points and is therefore not attributed with FPs). ** RAG Column will show the following colours for current and previous when:

Red => 30 Transactions Amber => 10 AND < 30 Transactions Green => 0 AND <10 Transactions White - No results available.

The Run Results column will display following when current and/or previous results are present: The results shown when no previous results are present:

Previous Transaction Version information not available. Perform Manual Check. The results shown when current and previous ratio results are Increased or Decreased:

Empty Transactions Increased or Empty Transactions Decreased. The results shown when current and previous ratio results are same:

Empty Transactions Unchanged.

* Check 13: Exclusion Objects Check Check 
* 13.1: Excluded object in common objects: This check is used to find out from dss_objects exceptions table. We can get the object names which were excluded in each snapshot and in case that object full name is also in the common objects (added and deleted), then it must be flagged as RED

* Check 13.1: Excluded object in common objects: This check fetches the number of excluded objects from the previous snapshot vs current snapshot and if delta is more than 5 %, flags it as red

* Check 14: DMT Alerts

* Check 14.1: Number of pending alerts in DMT

This check shows number of pending alerts in DMT. If the total number of alerts across all packages is greater 0 then RED, else Green. Validation report button shows the DMT packages alert summary. This check if ran from AOP, parse the DMT directory and count the package alerts. If the check is ran from Jenkins automation, jenkins send DMT alerts info to AOP during packaging only.

For Apps on AIP 8.3.4 or higher, the summary additionally shows the number of ignored alerts and the RAG is based on number of alerts that are not ignored.

* Check 15: AFP/EPF Validations 
* Check 15.1: Modified objects check

If the transaction is coming as modified though there is no object status modified in the transaction, so in that case that check should be flagged as red and report should be given on such transactions.

* Check 15.2: Shared counter check

If the transaction is coming as modified and the shared counter of the modified objects is quite high. Suppose more than 100, such transactions should be reported and that check should be flagged as red.

* Check 15.3: Same transaction check

If the same transaction is coming as added and deleted, then that check should be flagged as red.

* Check 16: Added or Lost Metrics Check 
* 16.1: Added or Lost Metrics check

This check shows whether new metrics added in the current re scan or if there is any metrics lost as compared to the previous re scan.

* Check 17: AEP Check 
* 17.1: AEFP/AETP ratio check

    AEFP/AETP ratio should be 70/30 ideally (make the threshold configurable). If the ratio is not compliant then it 
 should be flagged as red and Irrespective of the ratio there should be an option to export the list of AETP objects (excluding unchanged objects)
   
* 17.2: AFP has moved to technical Objects check

This check any object which was earlier contributing to AFP has moved to technical Objects (if yes then this check should be flagged as red and a list of those objects with their previous transaction entry points should be populated )


<a name="KnownIssues"></a>
## Known issues
* none reported. Please report the issues to tooling team

<a name="Limitations"></a>
## Limitations and potential enhancements
add any if known enhancement

<a name="VR"></a>
## Versions
Version 1.0.0 


<a name="RN"></a>
##  Release Notes
Version 1.0.0 Updated Report name 


 





