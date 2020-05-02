## Team Members
Aniruddha Patil </br>
<br> Nikita Bafna </br> 
<br> Shivali Jejurkar </br> 

## Problem Statement

To understand and appreciate the architecture of the Apache Airavata MFT, we studied the transfer flows between two protocols and how the different components of the system interacted with each other by setting up MFT in our local system. We then decided to implement new transport system for the below protocols.
1. Google Drive
2. One Drive

## Differences from Initial Problem Statement

Our initial [Proposal](https://github.com/airavata-courses/NSA/wiki/Assignment-3-Proposal) was on contributing the feature of **Scheduling file transfers to Airavata's MFT**.

We were considering delivering certain API endpoints that could easily be integrated into the dashboard in the future.
We planned to build a scheduler and notification system outside of Apache Airavata MFT architecture, however it was expected to be integrated in the existing architecture.
Given the complexity of the project and time constraint, we addressed this challenge with our Apache Airavata Community and decided to not go ahead with this plan.

The communication about this can be found here:
<br> [Apache Airavata MFT : File Autotransfer](https://www.mail-archive.com/dev@airavata.apache.org/msg12564.html) </br>
<br> [Discussion - File Autotransfer](https://www.mail-archive.com/dev@airavata.apache.org/msg12642.html)
<br> [Apache Airavata MFT: Dashboard for session history](https://www.mail-archive.com/dev@airavata.apache.org/msg12568.html) </br>

## Problem Statement Development:

* After setting up the MFT in our local system, we first took a understanding of how the system works.
* We understood the functionality of the components like Agent, Controller, Transport Mediator, Resource service and secret service.
* We started discussion with Apache developer community and redefined our problem statement

## Methodology:

* We looked for the API provided by Google drive and One Drive, started discussion about their implementation with the Apache Developer community. 
<br>[Airavata MFT- Gdrive transport implementation](https://www.mail-archive.com/dev@airavata.apache.org/msg12664.html)</br>
<br>[Apache Airavata MFT - OneDrive transport implementation](https://www.mail-archive.com/dev@airavata.apache.org/msg12690.html)</br>
* We forked the Apache Airavta MFT codebase and look at the previous contributions to the project to understand the changes required to integrate Google drive transport protocol.
* We understood the parameters needed by the client to transfer files to and from the transport storage provider.
* We noted down all the places that needed changes.

## Implementation:

* After having all the necessary details, we started our development.
* For Secret Service, we decided to go ahead with Service account configuration as we needed to build a system to system application without the interference of a user.
* We have documented how to setup this account which will help users to get started for their accounts.
* For resource service, we checked how the files and folders are uploaded and downloaded and accordingly built our service.
<br> Documentation : [Google Drive Transport setup for MFT](https://docs.google.com/document/d/1ql3megjxd_4_t9ID23se9Lb8NFpY83e175XHoKYpYdg/edit) </br>
<br>Mail thread : [Google drive : MFT Transport Account setup Review](https://www.mail-archive.com/dev@airavata.apache.org/msg12733.html) </br>

## Evaluation:

## Conclusions and Outcomes

## Team Member Contributions:



* Testing of transfer : insert link here
* After the successful tests, we raised pull request to Apache Airavata : [Pull Request](https://github.com/apache/airavata-mft/pull/11)



### Protocol 2 : One Drive

