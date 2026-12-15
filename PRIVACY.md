# Master&Cuts for Jira — Privacy Policy

Last updated: 16 December 2026

Master&Cuts for Jira ("the app") is a Forge app for Jira, Confluence and Rovo. It is made by an independent developer as a hackathon demonstration.

## 1. What the app stores

1.1 The app keeps its own records in Atlassian Forge hosted storage. Each installation has its own storage, kept apart from every other installation.

1.2 It stores release records (issue keys, issue labels, show name, template and master versions, cut titles, approval and publish states, ripple results and fix-task jobs), master records (name, version and change note) and decision records (the decision text, its scope, the issue it was written in and when it was logged).

1.3 For new decisions, the app does not automatically store the Atlassian accountId of the person who logs them; decision records saved before this change may still hold one. The app also stores text you enter, such as decision text, change notes and issue titles, so any personal information typed there is kept with the record. Please do not type personal information you do not want stored.

## 2. What the app writes in your site

2.1 When you press its buttons, the app creates Jira issues and writes a Confluence run sheet page. Approval requests, made with the panel's Request approval button or through the Master&Cuts agent in Rovo, are added as Jira comments. These are your site's Jira and Confluence content, not app storage, and they follow your site's own permissions.

2.2 When an admin connects the Master&Cuts connector, the app saves the connection ID in its storage and writes one test object into Atlassian Teamwork Graph. The app writes nothing else to Teamwork Graph.

## 3. What leaves Atlassian

3.1 The app itself makes no calls to servers outside Atlassian. It runs only on Atlassian Forge, and its manifest declares no external fetch and no remote back end.

3.2 Rovo is an Atlassian service. When you chat with the Master&Cuts agent or use its actions (logging a decision or requesting approval), Atlassian Rovo handles that conversation. Depending on your organization's settings, Atlassian Rovo may use third-party hosted large language models as well as open models to generate its responses. Atlassian states: "The third-party LLM providers Atlassian uses do not retain your inputs and outputs, or use them to improve their services." See Atlassian's Rovo data use guide and the Atlassian Trust Center AI page: https://www.atlassian.com/trust/ai

## 4. Deletion

4.1 When the app is uninstalled, its hosted storage follows Atlassian's retention rules: "Data is retained for 28 days after the original installation is uninstalled, and a recovery request must be submitted within 21 days of that uninstallation." (Forge storage reference)

4.2 Jira issues, comments and Confluence pages the app created are your site's content. Manage or delete them in Jira and Confluence.

## 5. Changes and contact

5.1 This policy may change with the app; the date above shows the latest version.

5.2 Contact: kkwonjubu@gmail.com
