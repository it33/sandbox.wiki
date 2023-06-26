# OpenOps

OpenOps is an open source, AI-enhanced chat collaboration sandbox to accelerate responsible evaluation of generative AI models applied to real world workflows. OpenOps:

* Enables AI exploration with full data control in a multi-user pilot.
* Supports broad ecosystem of AI models from OpenAI and Microsoft to open source LLMs from Hugging Face.
* Speeds development of custom security, compliance and data custody policy from early evaluation to future scale.

Unliked closed source, vendor-controlled environments for integration private conversations, workflow and generative AI, OpenOps provides an open source, customer-controlled platform for AI exploration with full data data control.

| Demo | Use Case Example |
|:---|:---|
| [![Watch the video](https://github-production-user-asset-6210df.s3.amazonaws.com/177788/244097585-1dbe51fa-fb6c-411f-9e18-4e2c99d4c2f2.png)](https://community.mattermost.com/files/k4gdq47njfg6uxuzr5toq5eb4a/public?h=_Lu6LPIGENzL15vfKYSw3AId2yKSGAGySMH9nCRBr24) | **Discussion Summarization** - Within the OpenOps sandbox a private discussion can be analyzed and summarized by an AI bot and backend to help end users more quickly and easily consume information without any data leaving the self-contained system (see [Use Cases](#use-cases) for more examples). |

## Why OpenOps?

Everyone’s in a race to deploy generative AI solutions, but need to do so in a responsible and safe way. OpenOps lets you run powerful models in a safe sandbox to establish the right safety protocols before rolling out.

- **Step 1:** Set up the OpenOps collaboration sandbox, which is a self-hosted service providing multi-user chat and integration with GenAI. 

- **Step 2:** Evaluate different GenAI providers, from public SaaS services like OpenAI to fully local open source models, based on your security and privacy requirements.

- **Step 3:** Invite select early adopters and trust and safety colleagues to explore and evaluate based on their workflows. Observe behavior and record user feedback, and identify issues. Iterate on workflows and usage policies. Consider issues such as data leakage, legal / copyright, privacy, response correctness and appropriateness.

- **Step 4:** Set and implement policies as availability is incrementally rolled out.

## What does OpenOps include? 

Deploying the OpenOps sandbox includes the following componenents: 
- 🏰 **Mattermost Server** - Open source, self-hosted alternative to Discord and Slack for strict security environments with playbooks/workflow automation, tools integration, real time 1-1 and group messaging, audio calling and screenshare.  
- 📙 **PostgreSQL** - Database for storing private data from multi-user, chat collaboration discussions and audit history.    
- 🤖 **Mattermost AI plugin** - Extension of Mattermost platform for AI bot and generative AI integration. 
- 🦙 **Open Source, Self-Hosted LLM models** - Models for evaluation and use case development via Hugging Face. 
- 🧠  **(Optional) Closed Source, Vendor-Hosted AI models** - SaaS-based GenAI models from Azure AI, OpenAI & Anthropic.  
- 📱 **(Optional) Mattermost Mobile and Desktop Apps** - End user apps for future production deployment. 

## How do I start? 

- 💻 Local Install - [Follow instructions for local installation](https://github.com/mattermost/mattermost-plugin-ai#local). 
- ☁️ Cloud Evaluation Environment - [Follow instructions to run in cloud evaluation environment](https://github.com/mattermost/mattermost-plugin-ai#gitpod) using [GitPod](https://www.gitpod.io/) 

## Troubleshooting 

- 

## Use Cases 

| Demo | Use Case Example |
|:---|:---|
| [![Watch the video](https://github.com/it33/sandbox/assets/177788/9bd6db92-9b1b-4c79-bdb6-640653077304)](https://github.com/mattermost/mattermost-plugin-ai/assets/3191642/5282b066-86b5-478d-ae10-57c3cb3ba038) | Conversation - Chat with an LLM right inside the Mattermost interface. Answer are streamed so you don't have to wait:|


| Demo | Use Case Example |
|:---|:---|
| [![Watch the video](https://github-production-user-asset-6210df.s3.amazonaws.com/177788/244097585-1dbe51fa-fb6c-411f-9e18-4e2c99d4c2f2.png)](https://community.mattermost.com/files/k4gdq47njfg6uxuzr5toq5eb4a/public?h=_Lu6LPIGENzL15vfKYSw3AId2yKSGAGySMH9nCRBr24) | **Discussion Summarization** - Within the OpenOps sandbox a private discussion can be analyzed and summarized by an AI bot and backend to help end users more quickly and easily consume information without any data leaving the self-contained system (see [Use Cases](#use-cases) for more examples). |







| Demo | Use Case Example |
|:---|:---|
| https://github.com/mattermost/mattermost-plugin-ai/assets/3191642/f375f1a2-61bf-4ae1-839b-07e44461809b | **Discussion Summarization** - Within the OpenOps sandbox a private discussion can be analyzed and summarized by an AI bot and backend to help end users more quickly and easily consume information without any data leaving the self-contained system (see [Use Cases](#use-cases) for more examples). |





### Thread Summarization
Use the post menu or the `/summarize` command to get a summary of the thread in a DM:

![Summarizing Thread](/img/summarize_thread.png)

### Answer questions about Threads
Respond to the bot post to ask follow up questions:

https://github.com/mattermost/mattermost-plugin-ai/assets/3191642/6fed05e2-ee68-40db-9ee4-870c61ccf5dd

### Chat anywhere
Just mention @ai anywhere in Mattermost to ask it to respond. It will be given the context of the thread you are participating in:

![Bot Chat](/img/mention_bot.png)

### React for me
Just for fun! Use the post menu to ask the bot to react to the post. It will try to pick an appropriate reaction.

https://github.com/mattermost/mattermost-plugin-ai/assets/3191642/5282b066-86b5-478d-ae10-57c3cb3ba038

### RLHF Feedback Collection
Bot posts will have 👍 👎 icons that will later be used to collect feedback for RLHF fine tuning. The idea would be to use this as input for RLHF fine tuning.




![image](https://github.com/it33/sandbox/assets/177788/52edf4ed-0c69-467b-aa30-1a820450a7a6)





