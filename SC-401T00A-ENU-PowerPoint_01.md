# SC-401T00A-ENU-PowerPoint_01.pptx

## Slide 4-12: Protect sensitive data in a digital world
- https://learn.microsoft.com/en-us/purview/information-protection
- https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp
- https://learn.microsoft.com/en-us/purview/insider-risk-management
- https://learn.microsoft.com/en-us/purview/dspm-for-ai

Instructor Notes: Big-picture data protection
Overview: Frame modern data risks across cloud, endpoints, and AI, and how Purview unifies classification, protection, monitoring, and response.
Key points:
- Map risks to controls: classification, labels, DLP, insider risk, and audit.
- Emphasise Zero Trust and least privilege as prerequisites for safe collaboration.

## Slide 13-14: Lab setup and roles
- https://learn.microsoft.com/en-us/purview/purview-permissions
- https://learn.microsoft.com/en-us/purview/purview-portal

Instructor Notes: Admin readiness
Overview: Ensure learners can access the portal and have the right role groups before labs.
Key points:
- Use least-privilege role groups rather than Global Admin.
- Validate access early to avoid lab delays.

## Slide 15-16: Information protection framework and "know your data"
- https://learn.microsoft.com/en-us/purview/information-protection#know-your-data
- https://learn.microsoft.com/en-us/purview/data-classification-overview

Instructor Notes: Classification foundation
Overview: Show how discovery and classification create the foundation for protection and governance.
Key points:
- Classification precedes protection and policy enforcement.
- Use explorers to validate coverage and gaps.

## Slide 17-22: Classify data for protection and governance
- https://learn.microsoft.com/en-us/purview/sit-sensitive-information-type-learn-about
Good video in here about low medium high
- https://learn.microsoft.com/en-us/purview/trainable-classifiers-learn-about
- https://learn.microsoft.com/en-us/purview/trainable-classifiers-get-started-with

Instructor Notes: Structured vs. unstructured classification
Overview: Contrast SITs for patterns with trainable classifiers for meaning/context.
Key points:
- Choose SITs for structured data; use classifiers for unstructured content.
- Plan training data quality to reduce false positives.

## Slide 23-27: Review and analyze classification and protection
- https://learn.microsoft.com/en-us/purview/purview-reports
- https://learn.microsoft.com/en-us/purview/data-classification-content-explorer
- https://learn.microsoft.com/en-us/purview/data-classification-activity-explorer

Instructor Notes: Insights and monitoring
Overview: Use reports and explorers to validate policy adoption and user activity.
Key points:
- Track label usage and DLP detections over time.
- Use filters to focus investigations on high-risk activity.

## Slide 29-36: Create and manage sensitive information types
- https://learn.microsoft.com/en-us/purview/sit-create-a-custom-sensitive-information-type
- https://learn.microsoft.com/en-us/purview/sit-learn-about-exact-data-match-based-sits
- https://learn.microsoft.com/en-us/purview/sit-document-fingerprinting

Instructor Notes: Custom detection
Overview: Build custom SITs using regex, keyword dictionaries, EDM, and document fingerprinting.
Key points:
- EDM reduces false positives for known datasets.
- Document fingerprinting matches form structure, not keywords.

## Slide 38-49: Create and configure sensitivity labels
- https://learn.microsoft.com/en-us/purview/sensitivity-labels
- https://learn.microsoft.com/en-us/purview/create-sensitivity-labels
- https://learn.microsoft.com/en-us/purview/encryption-sensitivity-labels
- https://learn.microsoft.com/en-us/purview/apply-sensitivity-label-automatically

Instructor Notes: Label lifecycle
Overview: Create labels, publish policies, and configure encryption and auto-labeling.
Key points:
- Labels must be published before users can apply them.
- Auto-labeling balances coverage with user impact via simulation.

## Slide 51-59: Apply and manage sensitivity labels
- https://learn.microsoft.com/en-us/purview/sensitivity-labels-office-apps
- https://learn.microsoft.com/en-us/purview/sensitivity-labels-teams-groups-sites
- https://learn.microsoft.com/en-us/purview/sensitivity-labels-meetings
- https://learn.microsoft.com/en-us/purview/ai-m365-copilot

Instructor Notes: Labeling in workloads
Overview: Apply labels in Office, Teams, SharePoint, and Copilot-supported experiences.
Key points:
- Container labels govern collaboration settings, not file encryption.
- Meeting labels drive lobby, presenter, and recording controls.

## Slide 61-66: Classify and protect on-premises data
- https://learn.microsoft.com/en-us/purview/deploy-scanner
- https://learn.microsoft.com/en-us/purview/deploy-scanner-configure-install

Instructor Notes: On-prem extension
Overview: Use the Information Protection scanner to discover and label files in file shares and SharePoint Server.
Key points:
- Start with discovery mode before enforcement.
- Ensure service accounts and prerequisites are in place.

## Slide 69-76: Describe Microsoft 365 encryption
- https://learn.microsoft.com/en-us/purview/office-365-encryption-in-the-microsoft-cloud-overview
- https://learn.microsoft.com/en-us/purview/microsoft-365-service-encryption
- https://learn.microsoft.com/en-us/purview/customer-key-overview

Instructor Notes: Encryption layers
Overview: Differentiate data-at-rest, in-transit, and service encryption with Customer Key options.
Key points:
- BitLocker provides baseline at-rest encryption.
- Customer Key adds customer-managed root keys for service encryption.

## Slide 77-83: Deploy message encryption in Microsoft Purview
- https://learn.microsoft.com/en-us/purview/ome
- https://learn.microsoft.com/en-us/purview/define-mail-flow-rules-to-encrypt-email
- https://learn.microsoft.com/en-us/purview/set-up-new-message-encryption-capabilities

Instructor Notes: Email protection
Overview: Configure Purview Message Encryption and enforce it via mail flow rules.
Key points:
- Choose Encrypt-Only vs. Do Not Forward based on business need.
- Use branding templates for trusted external experience.

## Slide 85-87: Labs and wrap-up
- https://learn.microsoft.com/en-us/purview/set-up-new-message-encryption-capabilities
- https://learn.microsoft.com/en-us/purview/sensitivity-labels

Instructor Notes: Lab flow
Overview: Sequence the labs so learners finish setup before applying labels and encryption.
Key points:
- Validate prerequisites before starting hands-on tasks.
- Encourage learners to test policies in controlled scenarios.
