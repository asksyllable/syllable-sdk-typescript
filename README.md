# syllable-sdk

Developer-friendly & type-safe TypeScript SDK specifically catered to leverage *syllable-sdk* API.

<div align="left">
    <a href="https://www.speakeasy.com/?utm_source=syllable-sdk&utm_campaign=typescript"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>

<!-- Start Summary [summary] -->
## Summary

SyllableSDK: 
# Syllable Platform SDK

Syllable SDK gives you the power of awesome AI agentry. 🚀

## Overview

The Syllable SDK provides a comprehensive set of tools and APIs to integrate powerful AI
capabilities into your communication applications. Whether you're building phone agents, chatbots,
virtual assistants, or any other AI-driven solutions, Syllable SDK has got you covered.

## Features

- **Agent Configuration**: Create and manage agents that can interact with users across various 
channels.
- **Channel Management**: Configure channels like SMS, web chat, and more to connect agents with 
users.
- **Custom Messages**: Set up custom messages that agents can deliver as greetings or responses.
- **Conversations**: Track and manage conversations between users and agents, including session 
management.
- **Tools and Workflows**: Leverage tools and workflows to enhance agent capabilities, such as data 
processing and API calls.
- **Data Sources**: Integrate data sources to provide agents with additional context and 
information.
- **Insights and Analytics**: Analyze conversations and sessions to gain insights into user 
interactions.
- **Permissions and Security**: Manage permissions to control access to various features and 
functionalities.
- **Language Support**: Define language groups to enable multilingual support for agents.
- **Outbound Campaigns**: Create and manage outbound communication campaigns to reach users 
effectively.
- **Session Labels**: Label sessions with evaluations of quality and descriptions of issues 
encountered.
- **Incident Management**: Track and manage incidents related to agent interactions.

## Seed deprecation

Seed is deprecated by Syllable. Leave it unset for new Prompt and Insight Tool configurations.
Configured values, including zero, remain stored and produce a nonblocking `llm-seed-deprecated`
warning in `validation_issues` on successful saves and configuration reads, including Prompt
history. Unset/null values do not produce this warning. Match the issue identifier and field
path, rather than the human-readable message. Existing support restrictions still apply;
`llm-seed-unsupported` reports known Anthropic sampling restrictions separately.

OpenAI and Azure OpenAI Chat Completions offer best-effort seed support where the model supports
it; Responses does not support seed. Anthropic does not support seed as a sampling parameter.
Google support depends on the model and API. Saved configuration and current warnings do not
establish the endpoint or seed handling of a past request. Sending seed does not prove it was
honored, and no sampling setting guarantees identical responses.

For more consistent outputs, pin a model snapshot where available and keep inputs, tools and
supported settings constant. Use temperature zero only where supported. Model and backend
changes can still affect output; reuse a saved response when identical text is required.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [syllable-sdk](#syllable-sdk)
* [Syllable Platform SDK](#syllable-platform-sdk)
  * [Overview](#overview)
  * [Features](#features)
  * [Seed deprecation](#seed-deprecation)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [File uploads](#file-uploads)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Authentication](#authentication)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add syllable-sdk
```

### PNPM

```bash
pnpm add syllable-sdk
```

### Bun

```bash
bun add syllable-sdk
```

### Yarn

```bash
yarn add syllable-sdk
```



### Model Context Protocol (MCP) Server

This SDK is also an installable MCP server where the various SDK methods are
exposed as tools that can be invoked by AI applications.

> Node.js v20 or greater is required to run the MCP server from npm.

<details>
<summary>Claude installation steps</summary>

Add the following server definition to your `claude_desktop_config.json` file:

```json
{
  "mcpServers": {
    "SyllableSDK": {
      "command": "npx",
      "args": [
        "-y", "--package", "syllable-sdk",
        "--",
        "mcp", "start",
        "--api-key-header", "..."
      ]
    }
  }
}
```

</details>

<details>
<summary>Cursor installation steps</summary>

Create a `.cursor/mcp.json` file in your project root with the following content:

```json
{
  "mcpServers": {
    "SyllableSDK": {
      "command": "npx",
      "args": [
        "-y", "--package", "syllable-sdk",
        "--",
        "mcp", "start",
        "--api-key-header", "..."
      ]
    }
  }
}
```

</details>

You can also run MCP servers as a standalone binary with no additional dependencies. You must pull these binaries from available Github releases:

```bash
curl -L -o mcp-server \
    https://github.com/{org}/{repo}/releases/download/{tag}/mcp-server-bun-darwin-arm64 && \
chmod +x mcp-server
```

If the repo is a private repo you must add your Github PAT to download a release `-H "Authorization: Bearer {GITHUB_PAT}"`.


```json
{
  "mcpServers": {
    "Todos": {
      "command": "./DOWNLOAD/PATH/mcp-server",
      "args": [
        "start"
      ]
    }
  }
}
```

For a full list of server arguments, run:

```sh
npx -y --package syllable-sdk -- mcp start --help
```
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).

### Lazy operation loading in Node.js

The `/node` entry point and its lazy SDK classes are generated for every SDK. No `gen.yaml` flag is needed; Node.js applications opt in to loading operation functions on first use by changing their import:

```typescript
import { SyllableSDK } from "syllable-sdk/node";

const sdk = new SyllableSDK();
```

The `/node` entry point keeps the same method signatures, pagination behaviour, and response helpers. Operation modules load through dynamic imports when a method is called. Models and error classes are shared with the standard entry points, rather than bundled into separate copies.

The standard package entry point and SDK subpaths retain their static imports. Keep using those entry points in browser bundles, including IIFE and UMD builds, to avoid dynamic-import chunks. Custom root exports may still load additional modules.

The Node SDK classes live in `src/sdk/*.lazy.ts`. Custom code regions in the standard SDK classes are not copied to these classes; apply any required customisations to their separate regions. Accept-header enums have the same values, but their enum objects are specific to each entry point.

Generated model schemas are constructed synchronously and cached on first use with either entry point. Importing a model does not construct its schema; parsing or inspecting a schema does. This does not require changing the configured Zod version.

`Object.freeze`, `Object.seal`, and `Object.preventExtensions` construct the schema and apply to the cached Zod object. Zod's own restrictions on frozen schemas still apply, including methods that install properties on first access.
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { SyllableSDK } from "syllable-sdk";

const syllableSDK = new SyllableSDK({
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  const result = await syllableSDK.agents.list({
    page: 0,
    searchFields: [
      "name",
    ],
    searchFieldValues: [
      "Some Object Name",
    ],
    startDatetime: "2023-01-01T00:00:00Z",
    endDatetime: "2024-01-01T00:00:00Z",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>

### [Agents](docs/sdks/agents/README.md)

* [list](docs/sdks/agents/README.md#list) - Agent List
* [create](docs/sdks/agents/README.md#create) - Create Agent
* [update](docs/sdks/agents/README.md#update) - Update Agent
* [agentLifecycleSummary](docs/sdks/agents/README.md#agentlifecyclesummary) - Agent Lifecycle Summary
* [agentListActiveLabels](docs/sdks/agents/README.md#agentlistactivelabels) - List Active Agent Labels
* [agentHistory](docs/sdks/agents/README.md#agenthistory) - Agent History
* [agentVersion](docs/sdks/agents/README.md#agentversion) - Agent Version
* [getById](docs/sdks/agents/README.md#getbyid) - Get Agent By Id
* [delete](docs/sdks/agents/README.md#delete) - Delete Agent
* [agentGetAvailableVoices](docs/sdks/agents/README.md#agentgetavailablevoices) - Get Available Agent Voices
* [agentGetAvailableSttProviders](docs/sdks/agents/README.md#agentgetavailablesttproviders) - Get Available Agent Stt Providers
* [postCardClickEvent](docs/sdks/agents/README.md#postcardclickevent) - Create Card Click Event

#### [Agents.Test](docs/sdks/test/README.md)

* [sendTestMessage](docs/sdks/test/README.md#sendtestmessage) - Send New Message

### [BridgePhrases](docs/sdks/bridgephrases/README.md)

* [list](docs/sdks/bridgephrases/README.md#list) - List Bridge Phrases
* [create](docs/sdks/bridgephrases/README.md#create) - Create Bridge Phrases
* [update](docs/sdks/bridgephrases/README.md#update) - Update Bridge Phrases
* [getById](docs/sdks/bridgephrases/README.md#getbyid) - Get Bridge Phrases
* [delete](docs/sdks/bridgephrases/README.md#delete) - Delete Bridge Phrases

### [Channels](docs/sdks/channels/README.md)

* [list](docs/sdks/channels/README.md#list) - Get Channels
* [create](docs/sdks/channels/README.md#create) - Create Channel
* [update](docs/sdks/channels/README.md#update) - Update Channel
* [delete](docs/sdks/channels/README.md#delete) - Delete Channel Target

#### [Channels.Targets](docs/sdks/targets/README.md)

* [availableTargets](docs/sdks/targets/README.md#availabletargets) - Available Targets List
* [list](docs/sdks/targets/README.md#list) - Get Channel Targets
* [create](docs/sdks/targets/README.md#create) - Assign A Channel Target
* [getById](docs/sdks/targets/README.md#getbyid) - Get A Channel Target
* [update](docs/sdks/targets/README.md#update) - Edit Channel Target

#### [Channels.Twilio](docs/sdks/twilio/README.md)

* [getById](docs/sdks/twilio/README.md#getbyid) - Get Twilio Channel By Id
* [~~update~~](docs/sdks/twilio/README.md#update) - Update Twilio Channel :warning: **Deprecated**
* [~~create~~](docs/sdks/twilio/README.md#create) - Create Twilio Channel :warning: **Deprecated**

##### [Channels.Twilio.Numbers](docs/sdks/numbers/README.md)

* [channelsTwilioNumbersA2pComplianceCheck](docs/sdks/numbers/README.md#channelstwilionumbersa2pcompliancecheck) - Verify Twilio Us A2P Compliance
* [add](docs/sdks/numbers/README.md#add) - Add Twilio Number
* [update](docs/sdks/numbers/README.md#update) - Update Twilio Number
* [list](docs/sdks/numbers/README.md#list) - List Twilio Phone Numbers
* [channelsTwilioSmsSetupOptions](docs/sdks/numbers/README.md#channelstwiliosmssetupoptions) - Sms Setup Options
* [channelsTwilioSmsSetup](docs/sdks/numbers/README.md#channelstwiliosmssetup) - Sms Setup

### [ConversationConfig](docs/sdks/conversationconfig/README.md)

* [getBridgePhrasesConfig](docs/sdks/conversationconfig/README.md#getbridgephrasesconfig) - Get Bridge Phrases Config
* [updateBridgePhrasesConfig](docs/sdks/conversationconfig/README.md#updatebridgephrasesconfig) - Update Bridge Phrases Config

### [Conversations](docs/sdks/conversations/README.md)

* [list](docs/sdks/conversations/README.md#list) - Conversations List

### [CustomMessages](docs/sdks/custommessages/README.md)

* [list](docs/sdks/custommessages/README.md#list) - Custom Messages List
* [create](docs/sdks/custommessages/README.md#create) - Create Custom Message
* [update](docs/sdks/custommessages/README.md#update) - Update Custom Message
* [customMessageHistory](docs/sdks/custommessages/README.md#custommessagehistory) - Custom Message History
* [customMessageVersion](docs/sdks/custommessages/README.md#custommessageversion) - Custom Message Version
* [getById](docs/sdks/custommessages/README.md#getbyid) - Get Custom Message By Id
* [delete](docs/sdks/custommessages/README.md#delete) - Delete Custom Message

### [Dashboards](docs/sdks/dashboards/README.md)

* [postListDashboard](docs/sdks/dashboards/README.md#postlistdashboard) - Post List Dashboards
* [postGetDashboard](docs/sdks/dashboards/README.md#postgetdashboard) - Post Fetch Info
* [~~postSessionEventsDashboard~~](docs/sdks/dashboards/README.md#postsessioneventsdashboard) - Post Session Events :warning: **Deprecated**
* [~~postSessionSummaryDashboard~~](docs/sdks/dashboards/README.md#postsessionsummarydashboard) - Post Session Summary :warning: **Deprecated**
* [~~postSessionTransfersDashboard~~](docs/sdks/dashboards/README.md#postsessiontransfersdashboard) - Post Session Transfers :warning: **Deprecated**
* [~~postSessionsDashboard~~](docs/sdks/dashboards/README.md#postsessionsdashboard) - Post Sessions :warning: **Deprecated**

### [DataSources](docs/sdks/datasources/README.md)

* [list](docs/sdks/datasources/README.md#list) - List Data Sources
* [create](docs/sdks/datasources/README.md#create) - Create Data Source
* [update](docs/sdks/datasources/README.md#update) - Update Data Source
* [getById](docs/sdks/datasources/README.md#getbyid) - Get Data Source
* [delete](docs/sdks/datasources/README.md#delete) - Delete Data Source

### [Directory](docs/sdks/directory/README.md)

* [directoryTagKeyExists](docs/sdks/directory/README.md#directorytagkeyexists) - Directory Tag Key Exists
* [list](docs/sdks/directory/README.md#list) - Directory Member List
* [create](docs/sdks/directory/README.md#create) - Create Directory Member
* [directoryMemberHistory](docs/sdks/directory/README.md#directorymemberhistory) - Get Directory Member History
* [getById](docs/sdks/directory/README.md#getbyid) - Get Directory Member By Id
* [update](docs/sdks/directory/README.md#update) - Update Directory Member
* [delete](docs/sdks/directory/README.md#delete) - Delete Directory Member
* [directoryMemberTestExtension](docs/sdks/directory/README.md#directorymembertestextension) - Test Directory Member Extension
* [directoryMemberRestore](docs/sdks/directory/README.md#directorymemberrestore) - Restore Directory Member
* [directoryMemberBulkLoad](docs/sdks/directory/README.md#directorymemberbulkload) - Bulk Load Directory Members
* [directoryMemberDownload](docs/sdks/directory/README.md#directorymemberdownload) - Download Directory Members

### [Events](docs/sdks/events/README.md)

* [list](docs/sdks/events/README.md#list) - Events List

### [Experiments](docs/sdks/experiments/README.md)

* [list](docs/sdks/experiments/README.md#list) - Experiments List
* [create](docs/sdks/experiments/README.md#create) - Create Experiment
* [getById](docs/sdks/experiments/README.md#getbyid) - Get Experiment By Id
* [update](docs/sdks/experiments/README.md#update) - Update Experiment
* [delete](docs/sdks/experiments/README.md#delete) - Delete Experiment
* [results](docs/sdks/experiments/README.md#results) - Get Experiment Results
* [experimentsStart](docs/sdks/experiments/README.md#experimentsstart) - Start Experiment
* [experimentsPause](docs/sdks/experiments/README.md#experimentspause) - Pause Experiment
* [experimentsStop](docs/sdks/experiments/README.md#experimentsstop) - Stop Experiment

### [Incidents](docs/sdks/incidents/README.md)

* [list](docs/sdks/incidents/README.md#list) - List Incidents
* [create](docs/sdks/incidents/README.md#create) - Create Incident
* [update](docs/sdks/incidents/README.md#update) - Update Incident
* [incidentGetOrganizations](docs/sdks/incidents/README.md#incidentgetorganizations) - Get Organizations
* [getById](docs/sdks/incidents/README.md#getbyid) - Get Incident By Id
* [delete](docs/sdks/incidents/README.md#delete) - Delete Incident

### [Insights](docs/sdks/insights/README.md)

* [insightsFileTestTranscript](docs/sdks/insights/README.md#insightsfiletesttranscript) - Uploaded File Tester Transcript
* [results](docs/sdks/insights/README.md#results) - Current Insight Workflow Results
* [list](docs/sdks/insights/README.md#list) - Insights List

#### [Insights.Folders](docs/sdks/folders/README.md)

* [list](docs/sdks/folders/README.md#list) - List Insights Upload Folders
* [create](docs/sdks/folders/README.md#create) - Create Insights Upload Folder
* [getById](docs/sdks/folders/README.md#getbyid) - Get Insights Folder Details
* [delete](docs/sdks/folders/README.md#delete) - Delete Insights Folder
* [update](docs/sdks/folders/README.md#update) - Update Insights Folder
* [uploadFile](docs/sdks/folders/README.md#uploadfile) - Upload Insights  Upload Folder
* [listFiles](docs/sdks/folders/README.md#listfiles) - Fetch Insights Upload Files
* [moveFiles](docs/sdks/folders/README.md#movefiles) - Move Insights Upload Files

#### [Insights.Tools](docs/sdks/syllablesdktools/README.md)

* [list](docs/sdks/syllablesdktools/README.md#list) - List Insight Tool Configurations
* [create](docs/sdks/syllablesdktools/README.md#create) - Create Insight Tool Configuration
* [getById](docs/sdks/syllablesdktools/README.md#getbyid) - Get Insight Tool Config By Id
* [delete](docs/sdks/syllablesdktools/README.md#delete) - Delete Insight Tool Configuration
* [update](docs/sdks/syllablesdktools/README.md#update) - Update Insights Tool Configuration
* [insightsToolTest](docs/sdks/syllablesdktools/README.md#insightstooltest) - Test Insights Tool
* [insightToolGetDefinitions](docs/sdks/syllablesdktools/README.md#insighttoolgetdefinitions) - Get Insight Tool Definitions

#### [Insights.Workflows](docs/sdks/workflows/README.md)

* [list](docs/sdks/workflows/README.md#list) - Insight Workflow List
* [create](docs/sdks/workflows/README.md#create) - Create Insight Workflow
* [insightsWorkflowConditionCatalog](docs/sdks/workflows/README.md#insightsworkflowconditioncatalog) - Insight Workflow Condition Catalog
* [getById](docs/sdks/workflows/README.md#getbyid) - Get Insight Workflow By Id
* [update](docs/sdks/workflows/README.md#update) - Update Insights Workflow
* [delete](docs/sdks/workflows/README.md#delete) - Delete Insights Workflow
* [listExecutions](docs/sdks/workflows/README.md#listexecutions) - List Insight Workflow Executions
* [listSessions](docs/sdks/workflows/README.md#listsessions) - List Insight Workflow Sessions
* [insightsWorkflowFiles](docs/sdks/workflows/README.md#insightsworkflowfiles) - List Insight Workflow Files
* [executionsSummary](docs/sdks/workflows/README.md#executionssummary) - Insight Workflow Executions Summary
* [inactivate](docs/sdks/workflows/README.md#inactivate) - Inactivate Insights Workflow
* [activate](docs/sdks/workflows/README.md#activate) - Activate Insights Workflow
* [queueWork](docs/sdks/workflows/README.md#queuework) - Queue Insights Workflow For Sessions/Files

### [~~LanguageGroups~~](docs/sdks/languagegroups/README.md)

* [~~list~~](docs/sdks/languagegroups/README.md#list) - List Language Groups :warning: **Deprecated**
* [~~create~~](docs/sdks/languagegroups/README.md#create) - Create Language Group :warning: **Deprecated**
* [~~update~~](docs/sdks/languagegroups/README.md#update) - Update Language Group :warning: **Deprecated**
* [~~getById~~](docs/sdks/languagegroups/README.md#getbyid) - Get Language Group :warning: **Deprecated**
* [~~delete~~](docs/sdks/languagegroups/README.md#delete) - Delete Language Group :warning: **Deprecated**
* [~~languageGroupsCreateVoiceSample~~](docs/sdks/languagegroups/README.md#languagegroupscreatevoicesample) - Create Voice Sample :warning: **Deprecated**

### [Organizations](docs/sdks/organizations/README.md)

* [organizationsGet](docs/sdks/organizations/README.md#organizationsget) - Get Current Organization
* [update](docs/sdks/organizations/README.md#update) - Update Current Organization
* [create](docs/sdks/organizations/README.md#create) - Create Organization
* [delete](docs/sdks/organizations/README.md#delete) - Delete Current Organization

#### [Organizations.SipIpRanges](docs/sdks/sipipranges/README.md)

* [list](docs/sdks/sipipranges/README.md#list) - List Organization Sip Ip Ranges
* [create](docs/sdks/sipipranges/README.md#create) - Create Organization Sip Ip Range
* [update](docs/sdks/sipipranges/README.md#update) - Update Organization Sip Ip Range
* [delete](docs/sdks/sipipranges/README.md#delete) - Delete Organization Sip Ip Range

### [Outbound.Batches](docs/sdks/batches/README.md)

* [list](docs/sdks/batches/README.md#list) - List Outbound Communication Batches
* [create](docs/sdks/batches/README.md#create) - Create Outbound Communication Batch
* [getById](docs/sdks/batches/README.md#getbyid) - Get Outbound Communication Batch
* [update](docs/sdks/batches/README.md#update) - Update Outbound Communication Batch
* [delete](docs/sdks/batches/README.md#delete) - Delete Outbound Communication Batch
* [upload](docs/sdks/batches/README.md#upload) - Upload Outbound Communication Batch
* [results](docs/sdks/batches/README.md#results) - Fetch Outbound Communication Batch Results
* [add](docs/sdks/batches/README.md#add) - Create Outbound Communication Request
* [remove](docs/sdks/batches/README.md#remove) - Delete Requests By List Of Reference Ids

### [Outbound.Campaigns](docs/sdks/campaigns/README.md)

* [list](docs/sdks/campaigns/README.md#list) - List Outbound Communication Campaigns
* [create](docs/sdks/campaigns/README.md#create) - Create Outbound Communication Campaign
* [getById](docs/sdks/campaigns/README.md#getbyid) - Get Outbound Communication Campaign
* [update](docs/sdks/campaigns/README.md#update) - Update Outbound Communication Campaign
* [delete](docs/sdks/campaigns/README.md#delete) - Delete Outbound Communication Campaign
* [outboundCampaignExcludedDates](docs/sdks/campaigns/README.md#outboundcampaignexcludeddates) - List Outbound Communication Campaign Excluded Dates

### [Permissions](docs/sdks/permissions/README.md)

* [list](docs/sdks/permissions/README.md#list) - List Permissions

### [Prompts](docs/sdks/prompts/README.md)

* [list](docs/sdks/prompts/README.md#list) - Prompt List
* [create](docs/sdks/prompts/README.md#create) - Create Prompt
* [update](docs/sdks/prompts/README.md#update) - Update Prompt
* [promptsListActiveLabels](docs/sdks/prompts/README.md#promptslistactivelabels) - List Active Prompt Labels
* [getById](docs/sdks/prompts/README.md#getbyid) - Get Prompt By Id
* [delete](docs/sdks/prompts/README.md#delete) - Delete Prompt
* [promptsHistory](docs/sdks/prompts/README.md#promptshistory) - Get Prompt History
* [promptGetSupportedLlms](docs/sdks/prompts/README.md#promptgetsupportedllms) - Get Supported Llm Configs

### [Pronunciations](docs/sdks/pronunciations/README.md)

* [pronunciationsGet](docs/sdks/pronunciations/README.md#pronunciationsget) - Get Pronunciations Dictionary
* [pronunciationsGetMetadata](docs/sdks/pronunciations/README.md#pronunciationsgetmetadata) - Get Pronunciations Metadata
* [pronunciationsDownloadCsv](docs/sdks/pronunciations/README.md#pronunciationsdownloadcsv) - Download Pronunciations Csv
* [pronunciationsUploadCsv](docs/sdks/pronunciations/README.md#pronunciationsuploadcsv) - Upload Pronunciations Csv
* [pronunciationsDeleteCsv](docs/sdks/pronunciations/README.md#pronunciationsdeletecsv) - Delete Pronunciations Dictionary

### [Roles](docs/sdks/roles/README.md)

* [list](docs/sdks/roles/README.md#list) - List Roles
* [create](docs/sdks/roles/README.md#create) - Create Role
* [update](docs/sdks/roles/README.md#update) - Update Role
* [getById](docs/sdks/roles/README.md#getbyid) - Get Role
* [delete](docs/sdks/roles/README.md#delete) - Delete Role

### [Services](docs/sdks/services/README.md)

* [list](docs/sdks/services/README.md#list) - Service List
* [create](docs/sdks/services/README.md#create) - Create Service
* [update](docs/sdks/services/README.md#update) - Update Service
* [getById](docs/sdks/services/README.md#getbyid) - Get Service By Id
* [delete](docs/sdks/services/README.md#delete) - Delete Service

### [SessionDebug](docs/sdks/sessiondebug/README.md)

* [getSessionDataBySid](docs/sdks/sessiondebug/README.md#getsessiondatabysid) - Get Session Data By Sid
* [getSessionDataBySessionId](docs/sdks/sessiondebug/README.md#getsessiondatabysessionid) - Get Session Data By Session Id
* [getSessionToolCallResultById](docs/sdks/sessiondebug/README.md#getsessiontoolcallresultbyid) - Get Session Tool Call Result By Id

### [SessionLabels](docs/sdks/sessionlabels/README.md)

* [getById](docs/sdks/sessionlabels/README.md#getbyid) - Get Label By Id
* [create](docs/sdks/sessionlabels/README.md#create) - Create Label
* [list](docs/sdks/sessionlabels/README.md#list) - Session Labels List

### [Sessions](docs/sdks/sessions/README.md)

* [list](docs/sdks/sessions/README.md#list) - Sessions List
* [getById](docs/sdks/sessions/README.md#getbyid) - Get A Single Session By Id
* [generateSessionRecordingUrls](docs/sdks/sessions/README.md#generatesessionrecordingurls) - Generate Recording Urls
* [sessionRecordingStream](docs/sdks/sessions/README.md#sessionrecordingstream) - Stream Recording

#### [Sessions.FullSummary](docs/sdks/fullsummary/README.md)

* [getById](docs/sdks/fullsummary/README.md#getbyid) - Get Full Session Summary By Id

#### [Sessions.Latency](docs/sdks/latency/README.md)

* [getById](docs/sdks/latency/README.md#getbyid) - Inspect Latency For Session

#### [Sessions.Timeline](docs/sdks/timeline/README.md)

* [getById](docs/sdks/timeline/README.md#getbyid) - Get Session Timeline By Id

#### [Sessions.Transcript](docs/sdks/transcript/README.md)

* [getById](docs/sdks/transcript/README.md#getbyid) - Get Session Transcript By Id

### [Takeouts](docs/sdks/takeouts/README.md)

* [create](docs/sdks/takeouts/README.md#create) - Create Takeout
* [takeoutsGetByJobId](docs/sdks/takeouts/README.md#takeoutsgetbyjobid) - Get Takeout
* [takeoutsGetFile](docs/sdks/takeouts/README.md#takeoutsgetfile) - Get File

### [Tools](docs/sdks/tools/README.md)

* [list](docs/sdks/tools/README.md#list) - Tool List
* [create](docs/sdks/tools/README.md#create) - Create Tool
* [update](docs/sdks/tools/README.md#update) - Update Tool
* [toolHistory](docs/sdks/tools/README.md#toolhistory) - Tool History
* [getByName](docs/sdks/tools/README.md#getbyname) - Tool Info
* [delete](docs/sdks/tools/README.md#delete) - Delete Tool

### [Users](docs/sdks/users/README.md)

* [list](docs/sdks/users/README.md#list) - List Users
* [create](docs/sdks/users/README.md#create) - Create User
* [update](docs/sdks/users/README.md#update) - Update User
* [delete](docs/sdks/users/README.md#delete) - Delete User
* [usersGetByEmail](docs/sdks/users/README.md#usersgetbyemail) - Get User
* [usersSendEmail](docs/sdks/users/README.md#userssendemail) - Send User Email
* [usersDeleteAccount](docs/sdks/users/README.md#usersdeleteaccount) - Request Removal Of This Account

### [V1](docs/sdks/v1/README.md)

* [list](docs/sdks/v1/README.md#list) - List Users
* [create](docs/sdks/v1/README.md#create) - Create User
* [update](docs/sdks/v1/README.md#update) - Update User
* [delete](docs/sdks/v1/README.md#delete) - Delete User
* [usersGetByEmail](docs/sdks/v1/README.md#usersgetbyemail) - Get User
* [usersSendEmail](docs/sdks/v1/README.md#userssendemail) - Send User Email
* [usersDeleteAccount](docs/sdks/v1/README.md#usersdeleteaccount) - Request Removal Of This Account

### [VoiceGroups](docs/sdks/voicegroups/README.md)

* [list](docs/sdks/voicegroups/README.md#list) - List Voice Groups
* [create](docs/sdks/voicegroups/README.md#create) - Create Voice Group
* [update](docs/sdks/voicegroups/README.md#update) - Update Voice Group
* [getById](docs/sdks/voicegroups/README.md#getbyid) - Get Voice Group
* [delete](docs/sdks/voicegroups/README.md#delete) - Delete Voice Group
* [voiceGroupsCreateVoiceSample](docs/sdks/voicegroups/README.md#voicegroupscreatevoicesample) - Create Voice Sample

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`agentsAgentGetAvailableSttProviders`](docs/sdks/agents/README.md#agentgetavailablesttproviders) - Get Available Agent Stt Providers
- [`agentsAgentGetAvailableVoices`](docs/sdks/agents/README.md#agentgetavailablevoices) - Get Available Agent Voices
- [`agentsAgentHistory`](docs/sdks/agents/README.md#agenthistory) - Agent History
- [`agentsAgentLifecycleSummary`](docs/sdks/agents/README.md#agentlifecyclesummary) - Agent Lifecycle Summary
- [`agentsAgentListActiveLabels`](docs/sdks/agents/README.md#agentlistactivelabels) - List Active Agent Labels
- [`agentsAgentVersion`](docs/sdks/agents/README.md#agentversion) - Agent Version
- [`agentsCreate`](docs/sdks/agents/README.md#create) - Create Agent
- [`agentsDelete`](docs/sdks/agents/README.md#delete) - Delete Agent
- [`agentsGetById`](docs/sdks/agents/README.md#getbyid) - Get Agent By Id
- [`agentsList`](docs/sdks/agents/README.md#list) - Agent List
- [`agentsPostCardClickEvent`](docs/sdks/agents/README.md#postcardclickevent) - Create Card Click Event
- [`agentsTestSendTestMessage`](docs/sdks/test/README.md#sendtestmessage) - Send New Message
- [`agentsUpdate`](docs/sdks/agents/README.md#update) - Update Agent
- [`bridgePhrasesCreate`](docs/sdks/bridgephrases/README.md#create) - Create Bridge Phrases
- [`bridgePhrasesDelete`](docs/sdks/bridgephrases/README.md#delete) - Delete Bridge Phrases
- [`bridgePhrasesGetById`](docs/sdks/bridgephrases/README.md#getbyid) - Get Bridge Phrases
- [`bridgePhrasesList`](docs/sdks/bridgephrases/README.md#list) - List Bridge Phrases
- [`bridgePhrasesUpdate`](docs/sdks/bridgephrases/README.md#update) - Update Bridge Phrases
- [`channelsCreate`](docs/sdks/channels/README.md#create) - Create Channel
- [`channelsDelete`](docs/sdks/channels/README.md#delete) - Delete Channel Target
- [`channelsList`](docs/sdks/channels/README.md#list) - Get Channels
- [`channelsTargetsAvailableTargets`](docs/sdks/targets/README.md#availabletargets) - Available Targets List
- [`channelsTargetsCreate`](docs/sdks/targets/README.md#create) - Assign A Channel Target
- [`channelsTargetsGetById`](docs/sdks/targets/README.md#getbyid) - Get A Channel Target
- [`channelsTargetsList`](docs/sdks/targets/README.md#list) - Get Channel Targets
- [`channelsTargetsUpdate`](docs/sdks/targets/README.md#update) - Edit Channel Target
- [`channelsTwilioGetById`](docs/sdks/twilio/README.md#getbyid) - Get Twilio Channel By Id
- [`channelsTwilioNumbersAdd`](docs/sdks/numbers/README.md#add) - Add Twilio Number
- [`channelsTwilioNumbersChannelsTwilioNumbersA2pComplianceCheck`](docs/sdks/numbers/README.md#channelstwilionumbersa2pcompliancecheck) - Verify Twilio Us A2P Compliance
- [`channelsTwilioNumbersChannelsTwilioSmsSetup`](docs/sdks/numbers/README.md#channelstwiliosmssetup) - Sms Setup
- [`channelsTwilioNumbersChannelsTwilioSmsSetupOptions`](docs/sdks/numbers/README.md#channelstwiliosmssetupoptions) - Sms Setup Options
- [`channelsTwilioNumbersList`](docs/sdks/numbers/README.md#list) - List Twilio Phone Numbers
- [`channelsTwilioNumbersUpdate`](docs/sdks/numbers/README.md#update) - Update Twilio Number
- [`channelsUpdate`](docs/sdks/channels/README.md#update) - Update Channel
- [`conversationConfigGetBridgePhrasesConfig`](docs/sdks/conversationconfig/README.md#getbridgephrasesconfig) - Get Bridge Phrases Config
- [`conversationConfigUpdateBridgePhrasesConfig`](docs/sdks/conversationconfig/README.md#updatebridgephrasesconfig) - Update Bridge Phrases Config
- [`conversationsList`](docs/sdks/conversations/README.md#list) - Conversations List
- [`customMessagesCreate`](docs/sdks/custommessages/README.md#create) - Create Custom Message
- [`customMessagesCustomMessageHistory`](docs/sdks/custommessages/README.md#custommessagehistory) - Custom Message History
- [`customMessagesCustomMessageVersion`](docs/sdks/custommessages/README.md#custommessageversion) - Custom Message Version
- [`customMessagesDelete`](docs/sdks/custommessages/README.md#delete) - Delete Custom Message
- [`customMessagesGetById`](docs/sdks/custommessages/README.md#getbyid) - Get Custom Message By Id
- [`customMessagesList`](docs/sdks/custommessages/README.md#list) - Custom Messages List
- [`customMessagesUpdate`](docs/sdks/custommessages/README.md#update) - Update Custom Message
- [`dashboardsPostGetDashboard`](docs/sdks/dashboards/README.md#postgetdashboard) - Post Fetch Info
- [`dashboardsPostListDashboard`](docs/sdks/dashboards/README.md#postlistdashboard) - Post List Dashboards
- [`dataSourcesCreate`](docs/sdks/datasources/README.md#create) - Create Data Source
- [`dataSourcesDelete`](docs/sdks/datasources/README.md#delete) - Delete Data Source
- [`dataSourcesGetById`](docs/sdks/datasources/README.md#getbyid) - Get Data Source
- [`dataSourcesList`](docs/sdks/datasources/README.md#list) - List Data Sources
- [`dataSourcesUpdate`](docs/sdks/datasources/README.md#update) - Update Data Source
- [`directoryCreate`](docs/sdks/directory/README.md#create) - Create Directory Member
- [`directoryDelete`](docs/sdks/directory/README.md#delete) - Delete Directory Member
- [`directoryDirectoryMemberBulkLoad`](docs/sdks/directory/README.md#directorymemberbulkload) - Bulk Load Directory Members
- [`directoryDirectoryMemberDownload`](docs/sdks/directory/README.md#directorymemberdownload) - Download Directory Members
- [`directoryDirectoryMemberHistory`](docs/sdks/directory/README.md#directorymemberhistory) - Get Directory Member History
- [`directoryDirectoryMemberRestore`](docs/sdks/directory/README.md#directorymemberrestore) - Restore Directory Member
- [`directoryDirectoryMemberTestExtension`](docs/sdks/directory/README.md#directorymembertestextension) - Test Directory Member Extension
- [`directoryDirectoryTagKeyExists`](docs/sdks/directory/README.md#directorytagkeyexists) - Directory Tag Key Exists
- [`directoryGetById`](docs/sdks/directory/README.md#getbyid) - Get Directory Member By Id
- [`directoryList`](docs/sdks/directory/README.md#list) - Directory Member List
- [`directoryUpdate`](docs/sdks/directory/README.md#update) - Update Directory Member
- [`eventsList`](docs/sdks/events/README.md#list) - Events List
- [`experimentsCreate`](docs/sdks/experiments/README.md#create) - Create Experiment
- [`experimentsDelete`](docs/sdks/experiments/README.md#delete) - Delete Experiment
- [`experimentsExperimentsPause`](docs/sdks/experiments/README.md#experimentspause) - Pause Experiment
- [`experimentsExperimentsStart`](docs/sdks/experiments/README.md#experimentsstart) - Start Experiment
- [`experimentsExperimentsStop`](docs/sdks/experiments/README.md#experimentsstop) - Stop Experiment
- [`experimentsGetById`](docs/sdks/experiments/README.md#getbyid) - Get Experiment By Id
- [`experimentsList`](docs/sdks/experiments/README.md#list) - Experiments List
- [`experimentsResults`](docs/sdks/experiments/README.md#results) - Get Experiment Results
- [`experimentsUpdate`](docs/sdks/experiments/README.md#update) - Update Experiment
- [`incidentsCreate`](docs/sdks/incidents/README.md#create) - Create Incident
- [`incidentsDelete`](docs/sdks/incidents/README.md#delete) - Delete Incident
- [`incidentsGetById`](docs/sdks/incidents/README.md#getbyid) - Get Incident By Id
- [`incidentsIncidentGetOrganizations`](docs/sdks/incidents/README.md#incidentgetorganizations) - Get Organizations
- [`incidentsList`](docs/sdks/incidents/README.md#list) - List Incidents
- [`incidentsUpdate`](docs/sdks/incidents/README.md#update) - Update Incident
- [`insightsFoldersCreate`](docs/sdks/folders/README.md#create) - Create Insights Upload Folder
- [`insightsFoldersDelete`](docs/sdks/folders/README.md#delete) - Delete Insights Folder
- [`insightsFoldersGetById`](docs/sdks/folders/README.md#getbyid) - Get Insights Folder Details
- [`insightsFoldersList`](docs/sdks/folders/README.md#list) - List Insights Upload Folders
- [`insightsFoldersListFiles`](docs/sdks/folders/README.md#listfiles) - Fetch Insights Upload Files
- [`insightsFoldersMoveFiles`](docs/sdks/folders/README.md#movefiles) - Move Insights Upload Files
- [`insightsFoldersUpdate`](docs/sdks/folders/README.md#update) - Update Insights Folder
- [`insightsFoldersUploadFile`](docs/sdks/folders/README.md#uploadfile) - Upload Insights  Upload Folder
- [`insightsInsightsFileTestTranscript`](docs/sdks/insights/README.md#insightsfiletesttranscript) - Uploaded File Tester Transcript
- [`insightsList`](docs/sdks/insights/README.md#list) - Insights List
- [`insightsResults`](docs/sdks/insights/README.md#results) - Current Insight Workflow Results
- [`insightsToolsCreate`](docs/sdks/syllablesdktools/README.md#create) - Create Insight Tool Configuration
- [`insightsToolsDelete`](docs/sdks/syllablesdktools/README.md#delete) - Delete Insight Tool Configuration
- [`insightsToolsGetById`](docs/sdks/syllablesdktools/README.md#getbyid) - Get Insight Tool Config By Id
- [`insightsToolsInsightsToolTest`](docs/sdks/syllablesdktools/README.md#insightstooltest) - Test Insights Tool
- [`insightsToolsInsightToolGetDefinitions`](docs/sdks/syllablesdktools/README.md#insighttoolgetdefinitions) - Get Insight Tool Definitions
- [`insightsToolsList`](docs/sdks/syllablesdktools/README.md#list) - List Insight Tool Configurations
- [`insightsToolsUpdate`](docs/sdks/syllablesdktools/README.md#update) - Update Insights Tool Configuration
- [`insightsWorkflowsActivate`](docs/sdks/workflows/README.md#activate) - Activate Insights Workflow
- [`insightsWorkflowsCreate`](docs/sdks/workflows/README.md#create) - Create Insight Workflow
- [`insightsWorkflowsDelete`](docs/sdks/workflows/README.md#delete) - Delete Insights Workflow
- [`insightsWorkflowsExecutionsSummary`](docs/sdks/workflows/README.md#executionssummary) - Insight Workflow Executions Summary
- [`insightsWorkflowsGetById`](docs/sdks/workflows/README.md#getbyid) - Get Insight Workflow By Id
- [`insightsWorkflowsInactivate`](docs/sdks/workflows/README.md#inactivate) - Inactivate Insights Workflow
- [`insightsWorkflowsInsightsWorkflowConditionCatalog`](docs/sdks/workflows/README.md#insightsworkflowconditioncatalog) - Insight Workflow Condition Catalog
- [`insightsWorkflowsInsightsWorkflowFiles`](docs/sdks/workflows/README.md#insightsworkflowfiles) - List Insight Workflow Files
- [`insightsWorkflowsList`](docs/sdks/workflows/README.md#list) - Insight Workflow List
- [`insightsWorkflowsListExecutions`](docs/sdks/workflows/README.md#listexecutions) - List Insight Workflow Executions
- [`insightsWorkflowsListSessions`](docs/sdks/workflows/README.md#listsessions) - List Insight Workflow Sessions
- [`insightsWorkflowsQueueWork`](docs/sdks/workflows/README.md#queuework) - Queue Insights Workflow For Sessions/Files
- [`insightsWorkflowsUpdate`](docs/sdks/workflows/README.md#update) - Update Insights Workflow
- [`organizationsCreate`](docs/sdks/organizations/README.md#create) - Create Organization
- [`organizationsDelete`](docs/sdks/organizations/README.md#delete) - Delete Current Organization
- [`organizationsOrganizationsGet`](docs/sdks/organizations/README.md#organizationsget) - Get Current Organization
- [`organizationsSipIpRangesCreate`](docs/sdks/sipipranges/README.md#create) - Create Organization Sip Ip Range
- [`organizationsSipIpRangesDelete`](docs/sdks/sipipranges/README.md#delete) - Delete Organization Sip Ip Range
- [`organizationsSipIpRangesList`](docs/sdks/sipipranges/README.md#list) - List Organization Sip Ip Ranges
- [`organizationsSipIpRangesUpdate`](docs/sdks/sipipranges/README.md#update) - Update Organization Sip Ip Range
- [`organizationsUpdate`](docs/sdks/organizations/README.md#update) - Update Current Organization
- [`outboundBatchesAdd`](docs/sdks/batches/README.md#add) - Create Outbound Communication Request
- [`outboundBatchesCreate`](docs/sdks/batches/README.md#create) - Create Outbound Communication Batch
- [`outboundBatchesDelete`](docs/sdks/batches/README.md#delete) - Delete Outbound Communication Batch
- [`outboundBatchesGetById`](docs/sdks/batches/README.md#getbyid) - Get Outbound Communication Batch
- [`outboundBatchesList`](docs/sdks/batches/README.md#list) - List Outbound Communication Batches
- [`outboundBatchesRemove`](docs/sdks/batches/README.md#remove) - Delete Requests By List Of Reference Ids
- [`outboundBatchesResults`](docs/sdks/batches/README.md#results) - Fetch Outbound Communication Batch Results
- [`outboundBatchesUpdate`](docs/sdks/batches/README.md#update) - Update Outbound Communication Batch
- [`outboundBatchesUpload`](docs/sdks/batches/README.md#upload) - Upload Outbound Communication Batch
- [`outboundCampaignsCreate`](docs/sdks/campaigns/README.md#create) - Create Outbound Communication Campaign
- [`outboundCampaignsDelete`](docs/sdks/campaigns/README.md#delete) - Delete Outbound Communication Campaign
- [`outboundCampaignsGetById`](docs/sdks/campaigns/README.md#getbyid) - Get Outbound Communication Campaign
- [`outboundCampaignsList`](docs/sdks/campaigns/README.md#list) - List Outbound Communication Campaigns
- [`outboundCampaignsOutboundCampaignExcludedDates`](docs/sdks/campaigns/README.md#outboundcampaignexcludeddates) - List Outbound Communication Campaign Excluded Dates
- [`outboundCampaignsUpdate`](docs/sdks/campaigns/README.md#update) - Update Outbound Communication Campaign
- [`permissionsList`](docs/sdks/permissions/README.md#list) - List Permissions
- [`promptsCreate`](docs/sdks/prompts/README.md#create) - Create Prompt
- [`promptsDelete`](docs/sdks/prompts/README.md#delete) - Delete Prompt
- [`promptsGetById`](docs/sdks/prompts/README.md#getbyid) - Get Prompt By Id
- [`promptsList`](docs/sdks/prompts/README.md#list) - Prompt List
- [`promptsPromptGetSupportedLlms`](docs/sdks/prompts/README.md#promptgetsupportedllms) - Get Supported Llm Configs
- [`promptsPromptsHistory`](docs/sdks/prompts/README.md#promptshistory) - Get Prompt History
- [`promptsPromptsListActiveLabels`](docs/sdks/prompts/README.md#promptslistactivelabels) - List Active Prompt Labels
- [`promptsUpdate`](docs/sdks/prompts/README.md#update) - Update Prompt
- [`pronunciationsPronunciationsDeleteCsv`](docs/sdks/pronunciations/README.md#pronunciationsdeletecsv) - Delete Pronunciations Dictionary
- [`pronunciationsPronunciationsDownloadCsv`](docs/sdks/pronunciations/README.md#pronunciationsdownloadcsv) - Download Pronunciations Csv
- [`pronunciationsPronunciationsGet`](docs/sdks/pronunciations/README.md#pronunciationsget) - Get Pronunciations Dictionary
- [`pronunciationsPronunciationsGetMetadata`](docs/sdks/pronunciations/README.md#pronunciationsgetmetadata) - Get Pronunciations Metadata
- [`pronunciationsPronunciationsUploadCsv`](docs/sdks/pronunciations/README.md#pronunciationsuploadcsv) - Upload Pronunciations Csv
- [`rolesCreate`](docs/sdks/roles/README.md#create) - Create Role
- [`rolesDelete`](docs/sdks/roles/README.md#delete) - Delete Role
- [`rolesGetById`](docs/sdks/roles/README.md#getbyid) - Get Role
- [`rolesList`](docs/sdks/roles/README.md#list) - List Roles
- [`rolesUpdate`](docs/sdks/roles/README.md#update) - Update Role
- [`servicesCreate`](docs/sdks/services/README.md#create) - Create Service
- [`servicesDelete`](docs/sdks/services/README.md#delete) - Delete Service
- [`servicesGetById`](docs/sdks/services/README.md#getbyid) - Get Service By Id
- [`servicesList`](docs/sdks/services/README.md#list) - Service List
- [`servicesUpdate`](docs/sdks/services/README.md#update) - Update Service
- [`sessionDebugGetSessionDataBySessionId`](docs/sdks/sessiondebug/README.md#getsessiondatabysessionid) - Get Session Data By Session Id
- [`sessionDebugGetSessionDataBySid`](docs/sdks/sessiondebug/README.md#getsessiondatabysid) - Get Session Data By Sid
- [`sessionDebugGetSessionToolCallResultById`](docs/sdks/sessiondebug/README.md#getsessiontoolcallresultbyid) - Get Session Tool Call Result By Id
- [`sessionLabelsCreate`](docs/sdks/sessionlabels/README.md#create) - Create Label
- [`sessionLabelsGetById`](docs/sdks/sessionlabels/README.md#getbyid) - Get Label By Id
- [`sessionLabelsList`](docs/sdks/sessionlabels/README.md#list) - Session Labels List
- [`sessionsFullSummaryGetById`](docs/sdks/fullsummary/README.md#getbyid) - Get Full Session Summary By Id
- [`sessionsGenerateSessionRecordingUrls`](docs/sdks/sessions/README.md#generatesessionrecordingurls) - Generate Recording Urls
- [`sessionsGetById`](docs/sdks/sessions/README.md#getbyid) - Get A Single Session By Id
- [`sessionsLatencyGetById`](docs/sdks/latency/README.md#getbyid) - Inspect Latency For Session
- [`sessionsList`](docs/sdks/sessions/README.md#list) - Sessions List
- [`sessionsSessionRecordingStream`](docs/sdks/sessions/README.md#sessionrecordingstream) - Stream Recording
- [`sessionsTimelineGetById`](docs/sdks/timeline/README.md#getbyid) - Get Session Timeline By Id
- [`sessionsTranscriptGetById`](docs/sdks/transcript/README.md#getbyid) - Get Session Transcript By Id
- [`takeoutsCreate`](docs/sdks/takeouts/README.md#create) - Create Takeout
- [`takeoutsTakeoutsGetByJobId`](docs/sdks/takeouts/README.md#takeoutsgetbyjobid) - Get Takeout
- [`takeoutsTakeoutsGetFile`](docs/sdks/takeouts/README.md#takeoutsgetfile) - Get File
- [`toolsCreate`](docs/sdks/tools/README.md#create) - Create Tool
- [`toolsDelete`](docs/sdks/tools/README.md#delete) - Delete Tool
- [`toolsGetByName`](docs/sdks/tools/README.md#getbyname) - Tool Info
- [`toolsList`](docs/sdks/tools/README.md#list) - Tool List
- [`toolsToolHistory`](docs/sdks/tools/README.md#toolhistory) - Tool History
- [`toolsUpdate`](docs/sdks/tools/README.md#update) - Update Tool
- [`usersCreate`](docs/sdks/users/README.md#create) - Create User
- [`usersCreate`](docs/sdks/v1/README.md#create) - Create User
- [`usersDelete`](docs/sdks/users/README.md#delete) - Delete User
- [`usersDelete`](docs/sdks/v1/README.md#delete) - Delete User
- [`usersList`](docs/sdks/users/README.md#list) - List Users
- [`usersList`](docs/sdks/v1/README.md#list) - List Users
- [`usersUpdate`](docs/sdks/users/README.md#update) - Update User
- [`usersUpdate`](docs/sdks/v1/README.md#update) - Update User
- [`usersUsersDeleteAccount`](docs/sdks/users/README.md#usersdeleteaccount) - Request Removal Of This Account
- [`usersUsersDeleteAccount`](docs/sdks/v1/README.md#usersdeleteaccount) - Request Removal Of This Account
- [`usersUsersGetByEmail`](docs/sdks/users/README.md#usersgetbyemail) - Get User
- [`usersUsersGetByEmail`](docs/sdks/v1/README.md#usersgetbyemail) - Get User
- [`usersUsersSendEmail`](docs/sdks/users/README.md#userssendemail) - Send User Email
- [`usersUsersSendEmail`](docs/sdks/v1/README.md#userssendemail) - Send User Email
- [`voiceGroupsCreate`](docs/sdks/voicegroups/README.md#create) - Create Voice Group
- [`voiceGroupsDelete`](docs/sdks/voicegroups/README.md#delete) - Delete Voice Group
- [`voiceGroupsGetById`](docs/sdks/voicegroups/README.md#getbyid) - Get Voice Group
- [`voiceGroupsList`](docs/sdks/voicegroups/README.md#list) - List Voice Groups
- [`voiceGroupsUpdate`](docs/sdks/voicegroups/README.md#update) - Update Voice Group
- [`voiceGroupsVoiceGroupsCreateVoiceSample`](docs/sdks/voicegroups/README.md#voicegroupscreatevoicesample) - Create Voice Sample
- ~~[`channelsTwilioCreate`](docs/sdks/twilio/README.md#create)~~ - Create Twilio Channel :warning: **Deprecated**
- ~~[`channelsTwilioUpdate`](docs/sdks/twilio/README.md#update)~~ - Update Twilio Channel :warning: **Deprecated**
- ~~[`dashboardsPostSessionEventsDashboard`](docs/sdks/dashboards/README.md#postsessioneventsdashboard)~~ - Post Session Events :warning: **Deprecated**
- ~~[`dashboardsPostSessionsDashboard`](docs/sdks/dashboards/README.md#postsessionsdashboard)~~ - Post Sessions :warning: **Deprecated**
- ~~[`dashboardsPostSessionSummaryDashboard`](docs/sdks/dashboards/README.md#postsessionsummarydashboard)~~ - Post Session Summary :warning: **Deprecated**
- ~~[`dashboardsPostSessionTransfersDashboard`](docs/sdks/dashboards/README.md#postsessiontransfersdashboard)~~ - Post Session Transfers :warning: **Deprecated**
- ~~[`languageGroupsCreate`](docs/sdks/languagegroups/README.md#create)~~ - Create Language Group :warning: **Deprecated**
- ~~[`languageGroupsDelete`](docs/sdks/languagegroups/README.md#delete)~~ - Delete Language Group :warning: **Deprecated**
- ~~[`languageGroupsGetById`](docs/sdks/languagegroups/README.md#getbyid)~~ - Get Language Group :warning: **Deprecated**
- ~~[`languageGroupsLanguageGroupsCreateVoiceSample`](docs/sdks/languagegroups/README.md#languagegroupscreatevoicesample)~~ - Create Voice Sample :warning: **Deprecated**
- ~~[`languageGroupsList`](docs/sdks/languagegroups/README.md#list)~~ - List Language Groups :warning: **Deprecated**
- ~~[`languageGroupsUpdate`](docs/sdks/languagegroups/README.md#update)~~ - Update Language Group :warning: **Deprecated**

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start File uploads [file-upload] -->
## File uploads

Certain SDK methods accept files as part of a multi-part request. It is possible and typically recommended to upload files as a stream rather than reading the entire contents into memory. This avoids excessive memory consumption and potentially crashing with out-of-memory errors when working with very large files. The following example demonstrates how to attach a file stream to a request.

> [!TIP]
>
> Depending on your JavaScript runtime, there are convenient utilities that return a handle to a file without reading the entire contents into memory:
>
> - **Node.js v20+:** Since v20, Node.js comes with a native `openAsBlob` function in [`node:fs`](https://nodejs.org/docs/latest-v20.x/api/fs.html#fsopenasblobpath-options).
> - **Bun:** The native [`Bun.file`](https://bun.sh/docs/api/file-io#reading-files-bun-file) function produces a file handle that can be used for streaming file uploads.
> - **Browsers:** All supported browsers return an instance to a [`File`](https://developer.mozilla.org/en-US/docs/Web/API/File) when reading the value from an `<input type="file">` element.
> - **Node.js v18:** A file stream can be created using the `fileFrom` helper from [`fetch-blob/from.js`](https://www.npmjs.com/package/fetch-blob).

```typescript
import { SyllableSDK } from "syllable-sdk";

const syllableSDK = new SyllableSDK({
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  const result = await syllableSDK.insights.folders.uploadFile({
    folderId: 444923,
    callId: "<id>",
  });

  console.log(result);
}

run();

```
<!-- End File uploads [file-upload] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { SyllableSDK } from "syllable-sdk";

const syllableSDK = new SyllableSDK({
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  const result = await syllableSDK.agents.list({
    page: 0,
    searchFields: [
      "name",
    ],
    searchFieldValues: [
      "Some Object Name",
    ],
    startDatetime: "2023-01-01T00:00:00Z",
    endDatetime: "2024-01-01T00:00:00Z",
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { SyllableSDK } from "syllable-sdk";

const syllableSDK = new SyllableSDK({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  const result = await syllableSDK.agents.list({
    page: 0,
    searchFields: [
      "name",
    ],
    searchFieldValues: [
      "Some Object Name",
    ],
    startDatetime: "2023-01-01T00:00:00Z",
    endDatetime: "2024-01-01T00:00:00Z",
  });

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`SyllableSDKError`](./src/models/errors/syllablesdkerror.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { SyllableSDK } from "syllable-sdk";
import * as errors from "syllable-sdk/models/errors";

const syllableSDK = new SyllableSDK({
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  try {
    const result = await syllableSDK.agents.list({
      page: 0,
      searchFields: [
        "name",
      ],
      searchFieldValues: [
        "Some Object Name",
      ],
      startDatetime: "2023-01-01T00:00:00Z",
      endDatetime: "2024-01-01T00:00:00Z",
    });

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.SyllableSDKError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.HTTPValidationError) {
        console.log(error.data$.detail); // ValidationError[]
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`SyllableSDKError`](./src/models/errors/syllablesdkerror.ts): The base class for HTTP error responses.
  * [`HTTPValidationError`](./src/models/errors/httpvalidationerror.ts): Validation Error. Status code `422`. *

<details><summary>Less common errors (17)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/httpclienterrors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/httpclienterrors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/httpclienterrors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/httpclienterrors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/httpclienterrors.ts): Unrecognised or unexpected error.


**Inherit from [`SyllableSDKError`](./src/models/errors/syllablesdkerror.ts)**:
* [`AgentErrorResponse`](./src/models/errors/agenterrorresponse.ts): Applicable to 4 of 211 methods.*
* [`CustomMessageErrorResponse`](./src/models/errors/custommessageerrorresponse.ts): Applicable to 4 of 211 methods.*
* [`PromptReasoningErrorResponse`](./src/models/errors/promptreasoningerrorresponse.ts): Unprocessable Entity. Status code `422`. Applicable to 2 of 211 methods.*
* [`PromptSchemaValidationErrorResponse`](./src/models/errors/promptschemavalidationerrorresponse.ts): Unprocessable Entity. Status code `422`. Applicable to 2 of 211 methods.*
* [`SessionLabelsListResponseBody`](./src/models/errors/sessionlabelslistresponsebody.ts): Bad request, including malformed datetime query parameters. Status code `400`. Applicable to 1 of 211 methods.*
* [`SessionsListSessionsResponseBody`](./src/models/errors/sessionslistsessionsresponsebody.ts): Bad request, including malformed datetime query parameters. Status code `400`. Applicable to 1 of 211 methods.*
* [`DirectoryMemberListResponseBody`](./src/models/errors/directorymemberlistresponsebody.ts): Bad request, including malformed datetime query parameters. Status code `400`. Applicable to 1 of 211 methods.*
* [`BatchFileCheckResult`](./src/models/errors/batchfilecheckresult.ts): Results of the check of a batch file. The check runs before any request is created. Status code `400`. Applicable to 1 of 211 methods.*
* [`OutboundCampaignListResponseBody`](./src/models/errors/outboundcampaignlistresponsebody.ts): Bad request, including malformed datetime query parameters. Status code `400`. Applicable to 1 of 211 methods.*
* [`SessionSummaryErrorResponse`](./src/models/errors/sessionsummaryerrorresponse.ts): Summary service unavailable or returned an invalid response. Applicable to 1 of 211 methods.*
* [`SessionsListResponseBody`](./src/models/errors/sessionslistresponsebody.ts): The request timed out. Status code `504`. Applicable to 1 of 211 methods.*
* [`ResponseValidationError`](./src/models/errors/responsevalidationerror.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { SyllableSDK } from "syllable-sdk";

const syllableSDK = new SyllableSDK({
  serverURL: "https://api.syllable.cloud",
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  const result = await syllableSDK.agents.list({
    page: 0,
    searchFields: [
      "name",
    ],
    searchFieldValues: [
      "Some Object Name",
    ],
    startDatetime: "2023-01-01T00:00:00Z",
    endDatetime: "2024-01-01T00:00:00Z",
  });

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to:
- route requests through a proxy server using [undici](https://www.npmjs.com/package/undici)'s ProxyAgent
- use the `"beforeRequest"` hook to add a custom header and a timeout to requests
- use the `"requestError"` hook to log errors

```typescript
import { SyllableSDK } from "syllable-sdk";
import { ProxyAgent } from "undici";
import { HTTPClient } from "syllable-sdk/lib/http";

const dispatcher = new ProxyAgent("http://proxy.example.com:8080");

const httpClient = new HTTPClient({
  // 'fetcher' takes a function that has the same signature as native 'fetch'.
  fetcher: (input, init) =>
    // 'dispatcher' is specific to undici and not part of the standard Fetch API.
    fetch(input, { ...init, dispatcher } as RequestInit),
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new SyllableSDK({ httpClient: httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name           | Type   | Scheme  | Environment Variable         |
| -------------- | ------ | ------- | ---------------------------- |
| `apiKeyHeader` | apiKey | API key | `SYLLABLESDK_API_KEY_HEADER` |

To authenticate with the API the `apiKeyHeader` parameter must be set when initializing the SDK client instance. For example:
```typescript
import { SyllableSDK } from "syllable-sdk";

const syllableSDK = new SyllableSDK({
  apiKeyHeader: process.env["SYLLABLESDK_API_KEY_HEADER"] ?? "",
});

async function run() {
  const result = await syllableSDK.agents.list({
    page: 0,
    searchFields: [
      "name",
    ],
    searchFieldValues: [
      "Some Object Name",
    ],
    startDatetime: "2023-01-01T00:00:00Z",
    endDatetime: "2024-01-01T00:00:00Z",
  });

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { SyllableSDK } from "syllable-sdk";

const sdk = new SyllableSDK({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `SYLLABLESDK_DEBUG` to `true`, `1`, `yes` or `on` (case-insensitive). Any other value leaves it off.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=syllable-sdk&utm_campaign=typescript)
