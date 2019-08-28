Welcome to the com.castsoftware.uc.rescanvalidate wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. <br/>Please consider all necessary steps to validate and to test the Extension in your environment before using it in production. The extension is published under GNU LGPL v3 open source license.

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

## **Introduction**

The Validation Extention executes page displays the results for the application having been run automatically as part of the after_snapshot extentions. The detail of the validation check results and actions are shown and explained below. <br/>Once the validation results have been reviewed the "Delivery advice (by Consultant) can be selected "Ready for Delivery" or "Rework Required", adding in comments if required and pressing the "Generate email summary of probes" button to email a summary of the check results.


<a name="situation"></a>
##  In what situation should you install this extension?
This extension should be used compulsorily for every application which will be re-scanned through CAST AIP.  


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
FP supported license key to be used.

<a name="Analysis"></a>
### Analysis processing
The extension will work after snapshot level (after all analyzers).

<a name="Checks"></a>
###  Checks to be performed upon analysis
The output will be shown in "Execute" tab of CMS in "Reports and Logs" section with  a link to open the report directly along with the path information.

<a name="expect"></a>
## What results can you expect?

This extension contains a set of queries which will be run against the Schema of an application and the output will be delivered in the form of Excel Workbook.<br/>
Please refer below url for detailed description of all validation checks.
https://doc.castsoftware.com/display/FBP/AOP+v3.5.1+-+Rescan+User+Guide


<a name="KnownIssues"></a>
## Known issues
- None

<a name="Limitations"></a>
## Limitations and potential enhancements
- None

<a name="RN"></a>
##  Release Notes
#### Version 1.0.3
- Issue with Batch file for connection.
- Added additional report with some checks available in AOP.
- The diag stability check
#### Version 1.0.2
- Issue with Check 8: Validation Diagnostics Stability.
- The checks which are AMBER are marked as GO . But, we need to validate those as well. Can we change the script to mark it as “NO GO”.
- AEFP:AETP ratio:
- Added the batch tool along with checks reports as well.
- Log validation check message issue says “Added and lost metric count
#### Version 1.0.1
- Updated the query for modified objects checks
#### Version 1.0.0
- Initial publication


 





