# Getting started with Cognigy.AI

## Overview

Cognigy.AI is an AI conversational platform with which you can build, deploy, and manage conversational experiences for your customers across various channels such as websites, mobile apps, messaging platforms, and voice assistants. 

With the no-code approach, your team can create and manage AI-powered conversations without coding and IT dependencies. The Natural Language Understanding(NLU) and the Generative AI integration facilitate human-like conversations to enhance personal connections with your customers. 

Cognigy.AI is for projects of any size and type, from small-scale chatbots to large-scale virtual assistant deployment. The flexible architecture will help you to adapt and evolve your conversational solutions over time and integrate them with your existing workflows.

If you are a beginner or are new to Cognigy.AI, use this guide as a reference document to understand the platform and navigate the basic functionalities.

[Learn more about the capabilities of Cognigy.AI](https://www.cognigy.com/platform/cognigy-ai)

## Installation and configuration

The Cognigy.AI User Interface is compatible with the below-listed browsers:

| Browser | Version |
--- | --- |
| Google Chrome | 112, 113 |
| Firefox | 112, 113 |
| Microsoft Edge | 112, 113 |
| Safari | 15.6,16.3 |

### Software requirements

To install the Cognigy.AI platform, a fully functional **Kubernetes cluster** is mandatory. It is recommended to use a managed Kubernetes cluster provided by common public cloud operators (Amazon EKS, Microsoft AKS, Google GKE).

Cognigy.AI is fully compatible with the following managed Kubernetes services:

* Amazon EKS (AWS EKS)
* Azure AKS

_Kubernets versions compatible with Cognigy.AI are specified in the [Cognigy.AI Helm Chart](https://www.google.com/url?q=https://github.com/Cognigy/cognigy-ai-helm-chart&sa=D&source=editors&ust=1709248088649960&usg=AOvVaw0T4Fo27xqypIf5AkVAM4HI)._

### Hardware requirements

To install Cognigy.AI with English as your default Natural Language Understanding (NLU), use a Kubernetes cluster that meets the following specifications:

* At least 6 x c5.2xlarge (AWS) or 6 x Standard_F8s_v2 (Azure) worker nodes or equivalent VMs with 8 CPU/16 GB RAM and x86_64 CPU architecture on other cloud providers.
* 100 GB root SSD storage per worker node.
* Kubernetes worker nodes are distributed across 3 Availability Zones (AZ) for high availability setup.
* 250 GB of block SSD storage for application databases (250 GB x 3 for 3-replica MongoDB setup).
* 10 GB of file system storage (EFS or other NFS-compatible equivalents) for application assets.

[Learn more about the prerequisites](https://www.google.com/url?q=https://docs.cognigy.com/ai/installation/overview/&sa=D&source=editors&ust=1709248088651530&usg=AOvVaw2L3fjiq1JIWZn2D0iKLezD)
## Installing Cognigy.AI

Perform the following steps to install Cognigy.AI:

1. Install MongoDB database with [MongoDB Helm Chart for Cognigy.AI](https://www.google.com/url?q=https://github.com/Cognigy/cognigy-mongodb-helm-chart&sa=D&source=editors&ust=1709248088652656&usg=AOvVaw2nOGZE9sOOBDIJ1mpRULtx). For the latest installation guide, refer  [README.md](https://www.google.com/url?q=https://github.com/Cognigy/cognigy-mongodb-helm-chart%23readme&sa=D&source=editors&ust=1709248088653045&usg=AOvVaw1LwDWIw0lrX6w_h-90LH2o).
2. Install Cognigy.AI with [Cognigy.AI Helm Chart](https://www.google.com/url?q=https://github.com/Cognigy/cognigy-ai-helm-chart&sa=D&source=editors&ust=1709248088653442&usg=AOvVaw2rc_10R0N8RuWw4MiDW7bf). For the latest installation guide, refer [README.md](https://www.google.com/url?q=https://github.com/Cognigy/cognigy-ai-helm-chart%23readme&sa=D&source=editors&ust=1709248088653719&usg=AOvVaw0DWcs10RMlGQMoY-Fh_xxD).

Once both Helm releases are successfully installed, open a web browser and visit the URL which you have set in serviceUi.host parameter Cognigy.AI Helm release.


You will now see the Cognigy.AI login screen:

![](https://github.com/Bineeta24/Cognigy/blob/main/image1.jpg)

Cognigy.Ai V4


[Learn more about Congingy.AI login and configuration](https://www.google.com/url?q=https://docs.cognigy.com/ai/installation/installation-process/&sa=D&source=editors&ust=1709248088654920&usg=AOvVaw1PlW5qTFg7M-IoUwL7qohv)

Welcome to the Project wiki!
