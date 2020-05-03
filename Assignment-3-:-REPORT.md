## Team Members
- Aniruddha Patil
- Nikita Bafna
- Shivali Jejurkar

## Problem Statement

To understand the architecture of Apache Airavata's Managed File Transfers, we studied the transfer flow between protocols and how the different components of the system interacted with each other. We did this by setting up MFT in our local systems. We then decided to extend the transport module with submodules for the following protocols:
1. Google Drive
2. One Drive

## Differences from Initial Problem Statement

Our initial [proposal](https://github.com/airavata-courses/NSA/wiki/Assignment-3-Proposal) was regarding the contribution of **Scheduling file transfers to Airavata's MFT**.

We were considering delivering certain API endpoints such that they could easily be integrated into the dashboard in the future.
We planned to build a scheduler and a notifier as modules leveraging the existing MFT architecture. However, upon discussions with the dev list, we realized that it was expected to be integrated in the existing architecture.
Given the complexity of the project and the time constraint from our side, we addressed this challenge with our Apache Airavata Community and decided not to go ahead with this plan.

The communication links about this can be found here:
- [Apache Airavata MFT : File Autotransfer](https://www.mail-archive.com/dev@airavata.apache.org/msg12564.html)
- [Discussion - File Autotransfer](https://www.mail-archive.com/dev@airavata.apache.org/msg12642.html)
- [Apache Airavata MFT: Dashboard for session history](https://www.mail-archive.com/dev@airavata.apache.org/msg12568.html)

## Problem Statement Development:

- After setting up MFT in our local system, we first got an understanding of how the system works.
- We understood the functionalities of key components like Agent, Controller, Transport Mediator, Resource Service and Secret Service.
- We started a discussion with the Apache developer community and redefined our problem statement.
- The developer community helped us with our questions that were raised and that helped in implementing our new proposal.

## Methodology:

* We looked for the API provided by Google drive and One Drive, started discussion about their implementation with the Apache Developer community. 
<br>[Airavata MFT- Gdrive transport implementation](https://www.mail-archive.com/dev@airavata.apache.org/msg12664.html)</br>
<br>[Apache Airavata MFT - OneDrive transport implementation](https://www.mail-archive.com/dev@airavata.apache.org/msg12690.html)</br>
* We forked the Apache Airavta MFT codebase and looked at the previous contributions to the project to understand the changes required to integrate Google drive and one drive transport protocol.
* We understood the parameters needed by the client to transfer files to and from the transport storage provider.
* We made a list of all the Java files that needed changes.

## Implementation:

### 1. Google Drive

* After having all the necessary details, we started our development.
* For Secret Service, we decided to go ahead with Service account configuration as we needed to build a system to system application without the interference of a user.
* For resource service, we checked how the files and folders are uploaded and downloaded and accordingly built our service.
* Once the above mechanism was finalized, we added a new transport module to begin with the implementation for MetadataCollector, Sender and Receiver of the Google drive system.
* We created proto files for the Secret and Resource service.
* We then build the stub files to extend support for Google drive to make gRPC communication with the API service.
* We have documented how to setup service account which will help users to get started for their accounts.
    - Documentation : [Google Drive Transport setup for MFT](https://docs.google.com/document/d/1ql3megjxd_4_t9ID23se9Lb8NFpY83e175XHoKYpYdg/edit)
    - Mail thread : [Google drive : MFT Transport Account setup Review](https://www.mail-archive.com/dev@airavata.apache.org/msg12733.html)

### 2. One Drive
- We created a scaffold for the OneDrive transport submodule in this [fork](https://github.com/aniruddhavpatil/airavata-mft/tree/develop)
- We required the emulation of the Microsoft Graph Explorer by our transport submodule without an intermediate login screen.

## Evaluation:

* After the successful tests, we raised pull request to Apache Airavata : [Pull Request](https://github.com/apache/airavata-mft/pull/11)

## Conclusions and Outcomes

## Team Member Contributions:


