---
title: Last Word Privacy Policy
---

# Last Word Privacy Policy

Effective December 18, 2026

Last Word is an independent Atlassian Forge app operated by Siddhartha Khuntia. It helps a person who is leaving a team, changing role or going on long leave find the work only they know, answer questions about it, and publish a handover page in Confluence. Successors can then search what the leaver wrote. This policy covers the app and this policy page. See also the [terms of service](terms/).

## Data Last Word processes

- **Work content the person using it can already see.** When someone presses Map my work, Last Word reads the Confluence pages and blog posts they created, the Jira work items assigned to them, the goals and projects they own, and who else has edited or commented on those items. It uses the Atlassian Teamwork Graph, with Confluence and Jira search as a fallback. Every read and write runs as the person using the app, so Last Word never sees anything they cannot.
- **What Last Word stores.** Last Word keeps one record per person in Forge hosted storage, keyed by their Atlassian account ID. It holds the mapped items (titles, links, types, status), the names or account IDs of other people who worked on them, the questions, the person's answers, an optional successor, and a link to the published page. Only that person can open or change the record. Nothing is stored about anyone else beyond the account IDs and display names that come back from Atlassian.
- **What Last Word writes.** When the person publishes, Last Word creates a handover page and a label in the Confluence space they choose. If they leave the option on, it adds a short comment pointing to the handover on each Confluence page and Jira work item they answered about. Access to those pages and comments follows the site's product permissions.

## Hosting, AI, and operations

Last Word runs on Atlassian Forge and uses Atlassian's Confluence, Jira, Teamwork Graph and Rovo services. To write interview questions it sends Atlassian Forge LLM the title, type and a short text excerpt (up to 1,200 characters) of up to ten items. This text can contain personal or confidential information. The prompt tells the model to treat that text as data. If the model fails, Last Word uses fixed template questions instead. Answers the person writes are not sent to the model.

Last Word does not use analytics or advertising and does not send data to any service outside Atlassian. Forge logs record operational information such as item counts, error codes and which data source was used. Last Word avoids putting page text, answers and names in logs. The developer can use these logs to troubleshoot the app, subject to the installation's log-sharing settings.

Cloudflare hosts this policy. Last Word adds no analytics to this page. Cloudflare may process IP addresses and request information to deliver and protect the site. GitHub handles visits to the support tracker and information users submit there. See the [Cloudflare privacy policy](https://www.cloudflare.com/privacypolicy/) and [GitHub privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## Retention and your choices

A person can press Delete my draft at any time, which removes their record from Forge storage. Publishing does not delete it. Pages and comments Last Word created stay in Confluence and Jira until someone deletes them there. Atlassian's [Forge storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/) governs app storage after uninstall, including a 28-day recovery retention period. Site administrators can manage the pages and comments in their own site.

To ask a privacy question or request access, correction or deletion of data Last Word holds about you, contact Siddhartha Khuntia through the [Last Word support tracker](https://github.com/sidkhuntia/last-word-privacy/issues/new). Keep personal data and site details out of the public issue and ask for a private follow-up. You can also contact your Atlassian site administrator for data held in your organization's Confluence or Jira site.
