# Email Test Manager Execution Reports

A UiPath process that emails the report of a UiPath Test Manager test execution as a PDF or Excel attachment.

It sends the same report you download from Test Manager: summary, results per test case, assertions with their messages, and screenshots. People get it in their inbox without opening Test Manager.

It runs in three ways. Choose one per trigger:

| Mode | When it runs | You set |
|---|---|---|
| **A. One execution** | When someone starts a job | `in_TestExecutionId` |
| **B. When a run finishes** | An Orchestrator event trigger fires when Test Manager reports a finished execution | `in_TestSetKey` |
| **C. Daily schedule** | An Orchestrator time trigger, a little after the test set's own schedule | `in_TestSetKey`, `in_MaxAgeHours` |

Nothing runs between reports. Each report is one short job of about 20 to 50 seconds.

## Contents

1. [Before you start](#before-you-start)
2. [Set up once](#set-up-once)
3. [Run it](#run-it)
4. [Input arguments](#input-arguments)
5. [How it works](#how-it-works)
6. [Troubleshooting](#troubleshooting)
7. [Project files](#project-files)

## Before you start

You need:

- UiPath Automation Cloud (or Automation Suite) with Orchestrator, Test Manager and Integration Service.
- A Test Manager project with test sets that run as automated executions.
- An Outlook 365 mailbox to send from.
- A robot to run the job: Cloud Serverless, or an unattended robot on Windows or Linux. The project is cross-platform.
- UiPath Studio, to open the project and publish it (or publish the package with the UiPath CLI).

## Set up once

### 1. Create an external app for Test Manager

The process calls the Test Manager API with its own app identity.

1. Go to **Admin > External Applications > Add Application**.
2. Choose **Confidential application**.
3. Under **Resources**, add **Test Manager** with these **Application scopes**:
   - `TM.Projects`
   - `TM.TestExecutions`
   - `TM.Attachments`
4. Save, then copy the **App ID** and **App Secret**.

### 2. Store the app in a Credential asset

In the Orchestrator folder where the process will run, create a **Credential** asset:

| Field | Value |
|---|---|
| Name | `TM_ExternalApp` (any name works; put it in `in_ExternalAppAssetName`) |
| Username | the App ID |
| Password | the App Secret |

The secret is never stored in the project. The process reads it as a SecureString and sends it to the token endpoint as HTTP Basic authentication.

If the asset is in another folder, either share it with the process's folder or set `in_AssetFolderPath` to its folder. In both cases the robot account needs access.

### 3. Publish the package and create the process

1. Open the project in Studio and publish it to Orchestrator.
2. In the folder from step 2, create a process from the package.

### 4. Choose the Outlook 365 connection

The email activity ships with **no connection selected**. Choose one in either place:

- **Orchestrator (recommended):** open the process, go to **Package Requirements > Connections**, and pick a Microsoft Outlook 365 connection.
- **Studio:** open `Workflows/Email_SendReport.xaml`, select **Send Email with Report Attached**, and pick the connection before publishing.

The email is sent from that connection's mailbox. The robot account must have access to the connection's folder.

### 5. Set the default arguments

On the process, set the arguments every run shares: `in_CloudUrl`, `in_OrganizationName`, `in_TenantName`, `in_ProjectKey` and `in_EmailTo`. Triggers and jobs use these defaults unless they override them. See [Input arguments](#input-arguments).

## Run it

### A. One execution

Use this to send the report of a specific execution, now.

1. In Test Manager, open **Test Results**, open the execution, and copy its ID (the GUID in the browser address bar).
2. In Orchestrator, start a job for the process with `in_TestExecutionId` set to that ID.

### B. When a run finishes (event trigger)

Use this to send a report automatically after every run of a test set.

1. In Integration Service, make sure there is a **UiPath Test Manager** connection that the process's folder can use.
2. In Orchestrator, open the process's folder and go to **Triggers > Add trigger > Create event trigger**.
3. **General details:** pick this process. In the arguments, set `in_TestSetKey` to the test set's key (for example `DEMO:12`) and leave `in_TestExecutionId` empty.
4. **Event details:**

   | Field | Value |
   |---|---|
   | Connector | UiPath Test Manager |
   | Connection | your Test Manager connection |
   | Event | Record Finished |
   | Object type | Test Execution |
   | Project | the project in `in_ProjectKey` |
   | Data filters | **Test set ID** equals the ID of the same test set as `in_TestSetKey` |

5. Save the trigger.

The event tells the process that an execution finished, but not which one. The process then reports the newest finished run of `in_TestSetKey`. The event arrives about a minute after the run ends, so that is the run that fired it.

For several test sets, add one trigger per test set, each with its own filter and `in_TestSetKey`. Without a data filter, every finished execution in the project fires the trigger, manual runs included. Leave `in_TestSetKey` empty in that case.

### C. Daily schedule (time trigger)

Use this when event triggers are not available, or when you want one report a day.

1. Check when the test set's own schedule runs and how long a run takes.
2. In Orchestrator, open the process's folder and go to **Triggers > Add trigger > Create time trigger**.
3. Schedule it a little after the run normally finishes. For example, a test set that runs at 8:00 PM and takes 30 minutes can be reported at 9:00 PM.
4. In the arguments, set `in_TestSetKey`, leave `in_TestExecutionId` empty, and set `in_MaxAgeHours` to a bit less than the time between runs (for example `12` for a daily run).

If the newest run is older than `in_MaxAgeHours` (for example, the tests did not run that day), the job logs a warning and sends nothing. That way nobody gets the previous report twice.

> Use B or C for a test set, not both. With both, each run is reported twice.

### From Studio

Set the arguments in **Main.xaml > Arguments** and run `Main.xaml`. Studio runs have no Orchestrator folder, so also set `in_AssetFolderPath` to the asset's folder.

## Input arguments

| Argument | Required | Default | Example | What it does |
|---|---|---|---|---|
| `in_CloudUrl` | Yes | `https://cloud.uipath.com` | `https://cloud.uipath.com` | Base URL of your UiPath cloud, without the organization |
| `in_OrganizationName` | Yes | | `myorg` | Organization name, as in your cloud URL |
| `in_TenantName` | Yes | | `DefaultTenant` | Tenant that holds Test Manager |
| `in_ProjectKey` | Yes | | `DEMO` | Test Manager project key (prefix) |
| `in_EmailTo` | Yes | | `qa-lead@example.com; pm@example.com` | Recipients, separated by `;` or `,` |
| `in_EmailCc` | No | empty | `team@example.com` | Cc recipients, same format |
| `in_ReportFormat` | No | `Pdf` | `Excel` | `Pdf` or `Excel` |
| `in_ExternalAppAssetName` | Yes | `TM_ExternalApp` | `TM_ExternalApp` | Name of the Credential asset (setup step 2) |
| `in_AssetFolderPath` | No | empty | `Shared` | Folder of the asset. Leave empty to use the process's folder. Needed for Studio runs |
| `in_TestExecutionId` | Mode A | empty | `a1b2c3d4-0000-0000-0000-000000000001` | Execution to report. When set, it wins over the other modes |
| `in_TestSetKey` | Modes B and C | empty | `DEMO:12` | Test set whose newest finished run is reported. Empty in mode B means any test set in the project |
| `in_MaxAgeHours` | No | `24` | `12` | Modes B and C: send nothing if the newest run finished longer ago than this. `0` turns the check off |
| `UiPathEventObjectId` | No | empty | | Set by Orchestrator when an event trigger starts the job. Leave it empty |

## How it works

1. Gets an access token for the external app (OAuth client credentials).
2. Without `in_TestExecutionId`: finds the newest finished execution of `in_TestSetKey` among the project's 100 most recently finished executions, and checks it is within `in_MaxAgeHours`.
3. Looks up the project and reads the execution's name.
4. Starts a report export: `POST .../testcaselogs/testexecution/{id}/export?fileExportType=Pdf|Excel`.
5. Checks the export job every 5 seconds until it is `Completed`, `Failed` or `Cancelled` (15 minute limit).
6. Downloads the file: `GET .../attachments/project/{attachmentId}/download`.
7. Emails it through Outlook 365 with the subject `Test execution report: <execution name>`.

The file is saved in the robot's temp folder under `TestManagerReports/<timestamp>/` with the name Test Manager gives it. The job log records each step.

**Why the API and not only the Test Manager connector:** the connector can download attachments, but it cannot start a report export or check the export job. The process therefore calls the Test Manager API for the whole flow, so there is only one credential to manage. The connector is still used for the event trigger in mode B.

## Troubleshooting

| Message in the job log | What to do |
|---|---|
| `Fill in these input arguments before running: ...` | Set the listed arguments on the process, trigger or job |
| `Could not get a Test Manager access token (HTTP 400/401)` | Check the App ID and secret in the asset, that the secret has not expired, and `in_CloudUrl` / `in_OrganizationName` |
| `Folder does not exist or the user does not have access to the folder` (error 1100) | The robot cannot see the asset's folder. Share the asset with the process's folder, or give the robot a role in that folder, and leave `in_AssetFolderPath` empty |
| `A folder is required for this action` | Studio run: set `in_AssetFolderPath` |
| `Could not find Test Manager project` (HTTP 401/403) | Check `in_ProjectKey` and `in_TenantName`, and that the app has `TM.Projects` |
| `Could not find test execution` | Check the ID and project key, and that the app has `TM.TestExecutions` |
| `No finished execution of ... is among the 100 most recently finished executions` | Check `in_TestSetKey`, or the test set has not run recently |
| `... finished at ..., more than N hours ago. No report is sent.` | No new run since the last report, or the trigger fires before the run ends. Move the time trigger later or raise `in_MaxAgeHours` |
| `Export job ... ended with status 'Failed'` | Test Manager could not build the file. Try again, or try the other format |
| `Could not download the report` | Check that the app has `TM.Attachments` |
| `Connection ... was not found in any folder visible to this user` | The robot cannot see the Outlook connection's folder. Give the robot a role in that folder, or create the connection in the process's folder |
| Email error about the connection | Pick an Outlook 365 connection (setup step 4) |
| Event trigger does not start a job | Check the trigger is enabled, the data filter uses the right test set ID, and the Test Manager connection is enabled |

## Project files

| File | Purpose |
|---|---|
| `Main.xaml` | Checks the arguments, chooses the mode, runs the steps, writes the email |
| `Workflows/TestManager_GetAccessToken.xaml` | Reads the Credential asset and gets an access token |
| `Workflows/TestManager_FindLatestExecution.xaml` | Finds the newest finished run of a test set (modes B and C) |
| `Workflows/TestManager_ExportExecutionReport.xaml` | Exports the report, waits for it, downloads it |
| `Workflows/Email_SendReport.xaml` | Sends the email with the report attached |

| Item | Value |
|---|---|
| Project type | Process, cross-platform, .NET 8, VB.NET expressions |
| Packages | UiPath.System.Activities, UiPath.WebAPI.Activities, UiPath.MicrosoftOffice365.Activities, UiPath.IntegrationService.Activities |
| Built with | Studio 27.0, UiPath.System.Activities 26.10 |

Automation Suite (on-premises): put your installation's base URL in `in_CloudUrl`.
