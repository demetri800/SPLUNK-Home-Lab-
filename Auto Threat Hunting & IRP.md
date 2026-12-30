## Automated Threat Hunting & Incident Response Lab


**Project Objective:** 

The primary objective of this project is to design and develop an automated threat hunting and incident response environment that strengthens practical skills in cybersecurity investigations, PowerShell scripting, Kali Linux, and security monitoring. This project will focus on advancing beyond basic threat detection by developing custom PowerShell security tools, conducting controlled adversary simulations using Kali Linux, analyzing suspicious activities, and automating investigative workflows through Splunk.

It will incorporate real-world Security Operations Center (SOC) methodologies, including threat hunting, log analysis, event correlation, evidence collection, incident triage, and response procedures. These activities will help develop the technical and analytical skills necessary to identify potential security threats, investigate malicious behavior, and determine appropriate remediation actions.

The final objective is to conduct a comprehensive simulated security incident investigation, document the findings using an incident case-management workflow, and produce a professional incident report containing a detailed timeline, technical evidence, MITRE ATT&CK mappings, impact assessment, and remediation recommendations.

________

## STAGE #1: LEARNING OBJECTIVE

**Stage Summary:** 

The primary objective of Stage 1 is to develop a foundational understanding of PowerShell scripting and its practical applications in cybersecurity investigations and Windows system administration. This stage will focus on learning PowerShell syntax, commands, variables, pipelines, conditional statements, loops, functions, and error handling. These concepts will be applied to retrieving and analyzing Windows system information, including running processes, network connections, and security event logs. Through hands-on exercises, the goal is to progressively develop the ability to independently write, troubleshoot, and execute PowerShell scripts that automate repetitive security investigation tasks. By the conclusion of this stage, a functional PowerShell investigation script will be developed to collect, filter, and export relevant Windows security information, establishing the foundation for more advanced threat hunting and automated incident response capabilities in subsequent stages.

____


**LESSON 1.1 - POWERSHELL COMMANDS AND PIPELINES**

_____


**Screenshot 1 — Process Enumeration (Get-Process)**

Executed the Get-Process cmdlet to retrieve information about active processes on the Windows 11 endpoint. This command provides visibility into running applications, process IDs, and resource consumption, establishing a foundation for endpoint investigations.

<img width="675" height="298" alt="Screenshot 2026-10-26 at 12 37 31 PM" src="https://github.com/user-attachments/assets/159eeb8f-eb2a-4181-910d-3198fd7cf004" />

____


**Screenshot 2 — PowerShell Pipeline (Select-Object)**

Utilized the PowerShell pipeline operator (|) to pass process information from Get-Process to Select-Object. Limited the output to the first five processes to demonstrate how pipelines can organize and control command results.

<img width="702" height="209" alt="Screenshot 2026-10-26 at 12 39 09 PM" src="https://github.com/user-attachments/assets/a3042320-83be-4273-a261-21e002f0f569" />

____

**Screenshot 3 — Process Property Selection**

Executed Get-Process with Select-Object to display specific process properties, including ProcessName, Id, and CPU. This demonstrated how to extract relevant information from PowerShell objects for targeted system analysis.

<img width="756" height="327" alt="Screenshot 2026-10-26 at 1 38 51 PM" src="https://github.com/user-attachments/assets/0b951ce5-26c4-4bf5-a86e-f8f27e18da98" />

____

**Screenshot 4 — Process Sorting and Analysis**

Combined Get-Process, Sort-Object, and Select-Object to identify the ten processes with the highest accumulated CPU time. This exercise demonstrated the ability to sort and analyze process information using multiple PowerShell commands.

<img width="1093" height="332" alt="Screenshot 2026-10-26 at 1 20 36 PM" src="https://github.com/user-attachments/assets/088f9ae6-1833-447a-818b-b136135da7c2" />


____


**LESSON 1.2 — VARIABLES, OBJECTS, and FILTERING**

**Objective:**

Develop a foundational understanding of how PowerShell stores, organizes, and filters information using variables and objects. Apply these concepts to retrieve Windows process data, examine individual properties, and isolate process activity based on defined investigative conditions. The goal is to being able to construct PowerShell commands that combine these techniques to retrieve specific security-related information.

___

**Step 1.2.1 — Understanding PowerShell variables**

A variable allows you to store information in memory and reference it later without repeatedly executing the original command.

**Screenshot #1 — Variable Assignment**

Created a PowerShell variable to store active Windows process information using the Get-Process cmdlet. Retrieved the number of stored process objects using the .Count property, demonstrating how variables can retain information for further analysis.
___

<img width="928" height="473" alt="Screenshot 2026-10-26 at 1 57 20 PM" src="https://github.com/user-attachments/assets/877b4d13-94f3-4c90-88a5-e02b775435fe" />

<img width="455" height="64" alt="Screenshot 2026-10-26 at 2 06 03 PM" src="https://github.com/user-attachments/assets/464c41b8-d2d2-4424-9f12-098fd3038c3e" />


____


**Step 1.2.2 — Understanding PowerShell objects**

When you execute Get-Process, PowerShell returns structured objects. Each process object contains individual properties that describe it.


**GitHub Screenshot #2 — PowerShell Object Properties**

Accessed individual properties of a Windows process object using PowerShell array indexing and the Select-Object cmdlet. Extracted the process name, process ID, and accumulated CPU time to demonstrate targeted retrieval of structured endpoint information.
___

<img width="849" height="369" alt="Screenshot 2026-10-26 at 2 15 40 PM" src="https://github.com/user-attachments/assets/5d0199cb-b978-4495-9076-44f5f6bd53d8" />


**Step 1.2.3 — Filtering processes using Where-Object**

Where-Object allows you to return only the objects that satisfy a particular condition. This is especially useful during security investigations when you're dealing with hundreds or thousands of records.

____

**GitHub Screenshot #3 — Process Filtering**

Utilized the Where-Object cmdlet and the -gt comparison operator to filter Windows processes based on accumulated CPU time. This exercise demonstrated how conditional filtering can isolate relevant process information during endpoint investigations.

____

Command Breakdown:

$_ — Current object

Represents the current process being examined as PowerShell evaluates each object in the pipeline.

.CPU — Object property

Specifies which property you're examining.

-gt — Greater than

Compares the CPU property's value against the number 100.

____

<img width="817" height="253" alt="Screenshot 2026-10-26 at 2 21 25 PM" src="https://github.com/user-attachments/assets/be33a212-a126-4d6b-af58-38883df9f591" />

_____

**Challenge #2 — Investigating a Specific Windows Process**

Scenario: As a SOC analyst, you're reviewing a Windows endpoint and want to identify all instances of svchost.exe running on the system.

_____


<img width="1200" height="197" alt="Screenshot 2026-11-07 at 11 38 33 AM" src="https://github.com/user-attachments/assets/1f3e4b55-27c5-4406-a8be-6fd23e75e10b" />

______

Developed a PowerShell command to identify active svchost process instances using the Where-Object cmdlet and the -eq comparison operator. Extracted relevant process properties to demonstrate the ability to independently filter and investigate specific Windows system processes.

____

**LESSON 1.3 — CONDITIONAL STATEMENTS**

**Objective:**

Develop an understanding of conditional statements and iterative programming in PowerShell, allowing scripts to evaluate security-related conditions and automatically perform different actions based on their findings.

By the end of this lesson, you will be able to:
- Use if, elseif, and else statements to evaluate conditions.
- Understand comparison and logical operators.
- Use foreach loops to process multiple values.
- Combine loops and conditional statements to evaluate Windows processes.
- Create a basic rule-based security analysis script using simulated authentication data.
These concepts form the foundation for automated security investigations.

_____

**Step: 1.3.1**

Monitoring Windows Security Event ID 4625, which represents a failed logon attempt.

You want your script to identify when an account exceeds a specified failed authentication threshold.
_____

**Screenshot #1 — Conditional Threshold Evaluation**
_____

<img width="680" height="132" alt="Screenshot 2026-11-07 at 12 12 35 PM" src="https://github.com/user-attachments/assets/e0c34f9a-7ae3-4cf6-a802-721d02b2a605" />
______

SOC application: This basic logic is one component of threshold-based detections. In an actual investigation, we'd need to count real authentication events within a defined time window and consider factors such as account, source address, and baseline activity.


**Exercise 1.3.2 — Building Multiple Conditions**

Classifying simulated authentication activity into three categories:
- Low activity: fewer than 5 failures.
- Review: 5–9 failures.
- High activity: 10 or more failures.

________

**Screenshot #2 — Multiple Conditional Statements**
_____

<img width="617" height="236" alt="Screenshot 2026-11-07 at 12 32 52 PM" src="https://github.com/user-attachments/assets/1119382c-3ae7-4301-afe6-eb11a314c212" />


**Exercise 1.3.3 — Create a foreach loop**

A loop allows you to execute a block of code repeatedly without manually running the same command each time. Imagine you're reviewing authentication activity involving multiple simulated accounts or events. Rather than analyzing one value at a time, you want the script to process an entire collection.

______

**Screenshot #3 — PowerShell Foreach Loop**
______

<img width="666" height="162" alt="Screenshot 2026-11-07 at 12 48 27 PM" src="https://github.com/user-attachments/assets/a8f03be9-6ead-4f74-be62-9232b7d0847b" />

_____

**Exercise 1.3.4 — Windows Process Inspection**

Writing a script that checks whether specific process names are currently running and reports the results. This is a basic form of automated endpoint inspection.

1. Defines three process names to examine.
2. Iterates through each process name.
3. Uses Get-Process to check for running instances.
4. Stores the returned results in an array.
5. Uses an if statement to determine whether any instances were found.
6. Displays the result for each process.

-ErrorAction SilentlyContinue suppresses non-terminating error messages, including those produced when no process matches a specified name.

Your results will depend on which applications are currently running.

____

**Screenshot #4 — Automated Process Inspection**
_____

<img width="801" height="318" alt="Screenshot 2026-11-07 at 1 17 48 PM" src="https://github.com/user-attachments/assets/bc26256f-f57c-46c5-8a7b-99905a17c995" />

_____


**Challenege #3 — Authentication Activity Classification**

Developed a PowerShell script using foreach iteration and conditional statements to classify simulated failed authentication counts. Implemented threshold-based logic to categorize activity as Low, Review, or High, demonstrating foundational security automation and decision-making capabilities.

_____

<img width="583" height="325" alt="Screenshot 2026-11-07 at 2 10 11 PM" src="https://github.com/user-attachments/assets/69ea8d2b-e6f0-429d-b562-2fb6085465b3" />


**LESSON 1.4 - Understanding PowerShell functions**

**Objective:** 

Develop the ability to create reusable PowerShell functions and implement error-handling mechanisms that allow security investigation scripts to execute reliably, accept input parameters, and respond appropriately to unexpected conditions.

**Exercise 1.4.1 — Create your first function**

_____

**Screenshot #1 — Creating a PowerShell Function**

_____

Developed a reusable PowerShell function to retrieve Windows process information using a configurable input parameter. Demonstrated function creation, parameter passing, and targeted process enumeration to support repeatable endpoint investigations.

_____

<img width="582" height="418" alt="Screenshot 2026-11-11 at 4 54 39 PM" src="https://github.com/user-attachments/assets/960226c7-b618-4d7e-a597-3dd62ef49f64" />


**Exercise 1.4.2 — Create an authentication classification function**

****Screenshot #2 — Parameterized Authentication Analysis****
_____

Developed a parameterized PowerShell function that uses conditional logic to classify simulated authentication failure counts. Integrated the function with a foreach loop, demonstrating reusable decision-making logic for security automation workflows.

_____

<img width="785" height="283" alt="Screenshot 2026-11-11 at 5 31 06 PM" src="https://github.com/user-attachments/assets/1cf5591c-68a3-4e76-a46d-fcfac52370f8" />

______

**Exercise 1.4.3 - Understanding error handling with try and catch**

During an investigation, your script might encounter an unavailable process, inaccessible file, or failed system command.
Without proper error handling, a script might terminate unexpectedly, continue with incomplete information, or produce misleading results.
PowerShell provides try and catch blocks to handle terminating errors
______

**Screenshot #3 — PowerShell Error Handling**

<img width="1097" height="181" alt="Screenshot 2026-11-14 at 12 30 42 PM" src="https://github.com/user-attachments/assets/670c6e34-d173-42ea-9cc8-c0f7c58fa479" />

________

Implemented PowerShell exception handling using try, catch, and -ErrorAction Stop to manage unsuccessful process queries. Demonstrated how security automation scripts can detect execution failures and provide informative warnings rather than silently ignoring errors.

**Exercise 1.4.4 — Combining Functions and Error Handling**

**Screenshot #4 — Reusable Process Investigation**
_____

<img width="896" height="248" alt="Screenshot 2026-11-14 at 1 46 18 PM" src="https://github.com/user-attachments/assets/de7599f5-6421-42fb-86d4-29859f1bc1b1" />

_____

<img width="1103" height="97" alt="Screenshot 2026-11-14 at 1 46 54 PM" src="https://github.com/user-attachments/assets/cde954e4-545b-4901-b0de-a8d958d0d413" />

_____

<img width="689" height="195" alt="Screenshot 2026-11-14 at 1 47 17 PM" src="https://github.com/user-attachments/assets/e55c6669-2a69-410f-bcde-a81814444e47" />

______

Developed a reusable PowerShell process investigation function incorporating parameterized queries, property selection, and exception handling. Tested both successful and unsuccessful process queries to demonstrate improved reliability and error reporting during automated endpoint investigations.

_____

**Challenge #4 — Process Status Checker**

Scenario: A SOC analyst wants a reusable PowerShell function that checks whether a specified process is running on a Windows endpoint.

The Function Must:
1. Accept a process name through a parameter called $Name.
2. Use Get-Process to query the process.
3. Implement try and catch for error handling.
4. Use -ErrorAction Stop.
5. Display a message when the process is found.
6. Display a warning when the query cannot retrieve the process.

<img width="998" height="237" alt="Screenshot 2026-11-14 at 1 43 35 PM" src="https://github.com/user-attachments/assets/13f6f9ed-fc0c-44bd-be39-1e1745bda286" />

_____

<img width="684" height="165" alt="Screenshot 2026-11-14 at 1 43 52 PM" src="https://github.com/user-attachments/assets/ba5cd1e8-e6b1-48c7-8fc6-36b65a2d2a35" />
_____

<img width="1011" height="64" alt="Screenshot 2026-11-14 at 1 44 10 PM" src="https://github.com/user-attachments/assets/2a128539-f284-422d-a8c9-6b8564066679" />

____


This distinction matters because not finding evidence is different from failing to collect evidence.

For example, you wouldn't want your incident report to claim that a suspicious process wasn't running if your investigation script actually failed to retrieve the process information.

______

**LESSON 1.5 — WINDOWS EVENT COLLECTOR**

**Objective:** Develop a functional PowerShell-based endpoint evidence collection tool capable of retrieving running process information, examining active network connections, collecting Windows Security events, and exporting investigation data into organized files.

The tool will incorporate functions, variables, conditional statements, pipelines, and exception handling to establish a foundation for automated threat hunting and incident response.

______

**GitHub Screenshot #1 — Project Initialization**

<img width="837" height="328" alt="Screenshot 2026-11-14 at 5 04 58 PM" src="https://github.com/user-attachments/assets/983a739f-c63a-4134-a0b2-ddab5b196ecc" />

_____

<img width="968" height="67" alt="Screenshot 2026-11-14 at 5 05 35 PM" src="https://github.com/user-attachments/assets/34d62a1e-c0a7-4750-befe-433e81e0794d" />

______


Established a dedicated PowerShell evidence collection workspace using dynamic Windows user paths and timestamp-based directories. This configuration organizes investigation artifacts and supports repeatable evidence collection without overwriting previous collection runs.

_____


**Function Parameter Troubleshooting**


<img width="1014" height="558" alt="Screenshot 2026-11-14 at 6 11 29 PM" src="https://github.com/user-attachments/assets/6ce7f628-3791-42fc-9419-396c287dba59" />

Identified and resolved an empty parameter issue within the PowerShell evidence collection function. Corrected the evidence directory variable assignment and validated successful CSV and JSON exports, demonstrating practical troubleshooting of function parameters and file path management.

______

**GitHub Screenshot #2: CSV evidence verification**


<img width="1049" height="301" alt="Screenshot 2026-12-03 at 2 48 50 PM" src="https://github.com/user-attachments/assets/95cbdd8d-fd21-4bc9-9d59-9e34cda79dca" />

_________

**GitHub Screenshot #3: JSON evidence verification**

________

<img width="1118" height="327" alt="Screenshot 2026-12-03 at 2 57 07 PM" src="https://github.com/user-attachments/assets/5c17a406-ca7f-43ea-a54f-a03db12e79ba" />

_______

**GitHub Screenshot #4: Saved investigation script**

_______

<img width="1256" height="688" alt="Screenshot 2026-12-03 at 2 59 21 PM" src="https://github.com/user-attachments/assets/e65e5935-46df-4dff-a18d-aa99419f8d16" />

______


**GitHub Screenshot #5: Network Function Implementation**


Implemented a PowerShell function to retrieve established TCP connections, select network properties and owning process IDs, and export the information into CSV format using conditional logic and error handling.

<img width="1104" height="187" alt="Screenshot 2026-12-04 at 10 58 43 AM" src="https://github.com/user-attachments/assets/26692f6b-0179-4eed-b795-973f3fad9949" />

_______

**GitHub Screenshot #6: Endpoint Evidence Script**

The purpose of these functions is to automatically collect evidence from the Windows 11 VM during a cybersecurity investigation.

Instead of manually running several PowerShell commands every time I investigate, I built one script called Collect-EndpointEvidence.ps1 that can perform those tasks for me.

There are two functions:
1. Save-ProcessEvidence — Investigates running Windows processes.
2. Save-NetworkEvidence — Investigates active TCP network connections.

These functions are correlated by process IDs this determines which processes may be associated with network connections.



<img width="701" height="485" alt="Screenshot 2026-12-04 at 11 22 39 AM" src="https://github.com/user-attachments/assets/a9ed8610-7276-4ec2-b46c-7481e4151cb4" />

______



<img width="958" height="472" alt="Screenshot 2026-12-09 at 11 52 22 AM" src="https://github.com/user-attachments/assets/21674cc1-f860-46f9-a551-70f92fdf9003" />


_________



Imported and inspected network evidence collected through a custom PowerShell function, verifying established TCP connections, endpoint addresses, ports, and owning process IDs.


<img width="947" height="245" alt="Screenshot 2026-12-09 at 12 57 28 PM" src="https://github.com/user-attachments/assets/34d05c4d-09c5-4561-b578-153836d2d80b" />

_______


<img width="983" height="221" alt="Screenshot 2026-12-10 at 8 38 41 AM" src="https://github.com/user-attachments/assets/def9f9d0-43b9-4fde-9f9d-6a486753b961" />


______

**ERROR AND TROUBLESHOOTING:**


**1. Objective**

Develop a PowerShell investigation script that imports saved TCP network connection records, identifies the processes associated with their recorded PIDs, and produces a structured correlation report containing:

Remote IP address

Remote port

Process ID (PID)

Process name

_______

**2. Problems Encountered**

Issue 1 — Null process ID

The script initially returned:

<img width="1000" height="555" alt="Screenshot 2026-12-16 at 10 20 38 AM" src="https://github.com/user-attachments/assets/32c0a2d0-2653-4186-a0e4-3f8a77931284" />


Cannot bind argument to parameter 'Id' because it is null.

This indicated that Get-Process was receiving a null value for its -Id parameter during some executions.

_________

**Issue 2 — Incorrect process names**

An early correlation report displayed Idle for several nonzero PIDs. Direct process lookups returned different process names, demonstrating that the report was inaccurate.

<img width="993" height="471" alt="Screenshot 2026-12-16 at 10 50 30 AM" src="https://github.com/user-attachments/assets/ef32aff1-f282-467a-88a3-a3ee33fa9bc9" />

_________


**Issue 3 — Missing report rows**

A later execution produced only one correlation row, despite the saved network evidence containing four records.

<img width="940" height="383" alt="Screenshot 2026-12-16 at 11 18 57 AM" src="https://github.com/user-attachments/assets/28008869-4d20-4da4-81dc-a018f90d8711" />

________

**Issue 4 — Unexpected variable contents**

$connections.Count produced no output, while Get-Variable confirmed that $connections existed and appeared to contain a single network connection object.

<img width="996" height="135" alt="Screenshot 2026-12-16 at 11 24 46 AM" src="https://github.com/user-attachments/assets/e670008e-0891-4c82-840f-d3a30b34e3af" />

______

**Solution:**

1. Examined the Get-Process -Id error
Process lookup was receiving a null value.

______


3. Selected RemoteAddress and OwningProcess from the imported records: Four records had populated PIDs.

<img width="992" height="189" alt="Screenshot 2026-12-16 at 11 30 33 AM" src="https://github.com/user-attachments/assets/9ec18a99-66a6-445d-9f38-42acf3c19ab0" />

_______


3. Used ForEach-Object to display each IP/PID pair: Confirmed that PID properties were accessible in the test loop.

<img width="770" height="147" alt="Screenshot 2026-12-16 at 11 32 17 AM" src="https://github.com/user-attachments/assets/0bf949d5-72d7-4d7e-80a2-ad55c5d583c5" />

______

4. Queried specific PIDs directly with Get-Process: Verified that the earlier Idle output was incorrect.

<img width="979" height="149" alt="Screenshot 2026-12-16 at 12 53 33 PM" src="https://github.com/user-attachments/assets/0900f347-f7bd-4e89-9538-1cf1b84c059b" />

______

5. Inspected $connections.Count and Get-Variable: The variable appeared to hold only one record.

<img width="1008" height="145" alt="Screenshot 2026-12-16 at 12 55 42 PM" src="https://github.com/user-attachments/assets/c38a95d8-999a-46f0-9dde-2dd57fc82784" />

6. Reimported the CSV using @(Import-Csv ...): Restored an array containing four connection records.

<img width="1013" height="57" alt="Screenshot 2026-12-16 at 12 56 34 PM" src="https://github.com/user-attachments/assets/f360956f-6282-48e6-a75a-02e5aed1ba70" />

______

8. Used separate variables for network and process objects: Made the correlation logic clearer and easier to troubleshoot: Made the correlation logic clearer and easier to troubleshoot. Executed the completed correlation script. Produced four correctly structured report rows.

<img width="995" height="527" alt="Screenshot 2026-12-16 at 1 12 41 PM" src="https://github.com/user-attachments/assets/b1af8617-fe2b-42ba-a83b-beb73a57ab9a" />

<img width="605" height="221" alt="Screenshot 2026-12-16 at 1 13 45 PM" src="https://github.com/user-attachments/assets/03c7b2e2-651a-4585-9d39-d9b5b8fb8303" />

_______

**Root Cause Analysis**

Confirmed: During troubleshooting, $connections did not consistently contain the expected four-record collection. Reimporting the saved CSV into an array restored all four records.

Not conclusively established: The exact command or action that changed the variable's contents, the initial null PID error, and the earlier incorrect Idle values. Their symptoms were corrected, but the available evidence does not prove a single underlying cause.

______

**Final Verification**

The successful execution displayed:

Imported connections: 4
Report rows: 4

The report identified three distinct process names across four connection records:

MpDefenderCoreService

svchost

StartMenuExperienceHost

The output showed remote addresses, remote ports, PIDs, and process names in a consistent table.

Limitation: The script compares saved network records with currently running processes. Because Windows may terminate processes and reuse PIDs, historical process ownership cannot be established conclusively using this method alone. Fresh evidence collection and additional correlation data are recommended.

______

**Lessons Learned**

The investigation reinforced how to verify PowerShell variable contents, distinguish arrays from individual objects, inspect pipeline data, handle unsuccessful process lookups, and validate output against its original evidence.

It also demonstrated an essential SOC troubleshooting principle: verify the data supplied to an investigative command before assuming the command itself is malfunctioning.

______


**Screenshot - Network-Collection**

Demonstrates successful collection of established TCP connections using the Save-NetworkEvidence PowerShell function.

<img width="1157" height="130" alt="Screenshot 2026-12-21 at 9 31 46 AM" src="https://github.com/user-attachments/assets/f6b7e3d6-f939-4292-b1ad-92a55de87bbb" />


_____

**Screenshot - lesson1.5-connection-validation.png**

 16 duplicate 
 TCP connection records with local ports, remote IPs, remote ports, and owning PIDs.

<img width="1239" height="423" alt="Screenshot 2026-12-21 at 9 36 31 AM" src="https://github.com/user-attachments/assets/33967232-e2d7-4efb-b1fb-8e2808944fcc" />
 
<img width="662" height="379" alt="Screenshot 2026-12-21 at 9 36 59 AM" src="https://github.com/user-attachments/assets/c355e228-37f4-4216-a32c-b3114c58d9c4" />

________

**Screenshot - lesson1.5-final-verification.png**

_______

Displays the corrected 16-row network-to-process correlation report, including populated RemotePort values and process names.

_______


<img width="1277" height="443" alt="Screenshot 2026-12-21 at 9 38 07 AM" src="https://github.com/user-attachments/assets/b6e3bf40-903e-413a-9b9b-6d4b41f0938c" />

<img width="851" height="366" alt="Screenshot 2026-12-21 at 9 38 20 AM" src="https://github.com/user-attachments/assets/a6c355b6-7b2e-45d9-9a74-28ed09d8c6f4" />

______


**Screenshot - lesson1.5-export-verification.png**

______

Verified the successful export of the PowerShell network-to-process correlation report to a CSV file. Used `Test-Path` to confirm the file exists and `Import-Csv` to validate that all 16 network connection records were saved. Resolved a filename mismatch that initially caused file verification to fail.

______

<img width="1216" height="40" alt="Screenshot 2026-12-21 at 10 06 19 AM" src="https://github.com/user-attachments/assets/c9ed1740-f0c4-4a52-8f16-53ee9a20fbd1" />
______
<img width="1210" height="69" alt="Screenshot 2026-12-21 at 10 06 38 AM" src="https://github.com/user-attachments/assets/8ab6a214-4058-4cfc-8829-56f80b88f707" />


_______

Screenshot - Saved-Script Execution 

Developed and executed Correlate-NetworkEvidence.ps1 to automate the analysis of collected network evidence. The script correlates TCP connections with Windows process information, handles unsuccessful process lookups, and generates a structured investigation report containing 16 connection records.

______

<img width="848" height="440" alt="Screenshot 2026-12-21 at 1 04 51 PM" src="https://github.com/user-attachments/assets/30102cf2-ceb9-4afa-a24e-1302d3b31668" />


## Stage 2 — Kali Linux & Networking Proficiency

This stage focuses on understanding network activity from an attacker's and SOC analyst's perspectives.
_____

**Lesson 2.1 — Identify your lab network**

_____

**Objective:**

Determine the IP addresses of the Kali Linux and Windows 11 VMs and understand how they're connected and establish which systems belong to my authorized lab environment.

_____

**Stage #2 Screenshot 1: Network Connectivity**

______

<img width="581" height="96" alt="Screenshot 2026-12-29 at 9 10 46 PM" src="https://github.com/user-attachments/assets/192ef7ed-a84f-4f06-be73-24b015319bf6" />

______

<img width="769" height="220" alt="Screenshot 2026-12-29 at 9 12 43 PM" src="https://github.com/user-attachments/assets/dd8de468-de55-4929-996b-c6966e803a06" />

_____

Description: 

Successfully established and verified network connectivity between Kali Linux (192.168.64.7) and Windows 11 (192.168.64.9) using ICMP echo requests. Confirmed that both virtual machines can communicate within the 192.168.64.0/24 subnet, establishing a functional network environment for upcoming Nmap scans, traffic analysis, and security investigations.

**Stage #2 Screenshot 2: nmap-host-discovery**

<img width="620" height="246" alt="Screenshot 2026-12-29 at 10 05 46 PM" src="https://github.com/user-attachments/assets/328ed8cb-9097-466d-bb85-8ceb23f33bad" />

Description:

Performed targeted Nmap host discovery against the Windows 11 virtual machine from Kali Linux, using ICMP probes to verify target availability within the authorized cybersecurity lab network.



**Stage #2 Screenshot 3: TCP-Port-Scan**
_____

<img width="633" height="250" alt="Screenshot 2026-12-30 at 2 51 56 PM" src="https://github.com/user-attachments/assets/779091e0-e15b-41db-b2a1-67cab5843756" />

______

Description:

Conducted a targeted TCP SYN scan against the Windows 11 lab endpoint to assess common Windows service ports, examine their states, and evaluate network exposure from Kali Linux.

**Stage #2 Screenshot 4: Process-Identification**

<img width="817" height="402" alt="Screenshot 2026-12-30 at 3 32 07 PM" src="https://github.com/user-attachments/assets/a4c2685a-d338-4cb1-b979-9c9384cdd766" />

Description:

Investigated the process associated with a listening Windows TCP endpoint by retrieving its PID, process name, and start time using PowerShell. Collected process metadata to support service identification and network exposure analysis.


**Stage #2 Screenshot 5: Service-Identification**

______

<img width="597" height="219" alt="Screenshot 2026-12-30 at 4 11 19 PM" src="https://github.com/user-attachments/assets/f74b8e95-53d4-4874-a207-f6a0a0cbdb37" />

_____

Description:

Investigated Windows services associated with a TCP listening process using PowerShell and CIM. Correlated service names, operational states, and process IDs to support endpoint service identification.

