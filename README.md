# AI-Powered LinkedIn Auto-Poster (n8n + Gemini)

This repository contains an n8n automation workflow that automatically generates and publishes highly engaging, formatted LinkedIn posts using Google's Gemini AI. It is currently configured to post updates and insights regarding the Oracle ecosystem (EBS, OIC).

## 🚀 Features
* **Fully Automated:** Runs on a scheduled trigger (e.g., daily or weekly).
* **AI Generation:** Uses a Gemini AI Agent to format text into highly readable LinkedIn posts with hooks, bullet points, headers, and hashtags.
* **Direct Integration:** Publishes directly to a personal LinkedIn profile via the LinkedIn API.

## 🛠️ Prerequisites
To use this workflow, you will need:
1. An active instance of [n8n](https://n8n.io/) (self-hosted or Cloud).
2. A **Google Gemini API Key** for the AI Agent node.
3. A **LinkedIn Developer App** with the `Share on LinkedIn` and `Sign In with LinkedIn using OpenID Connect` products enabled to get your Client ID and Client Secret.

## 📥 How to Import and Use
1. Download the `linkedin-autoposter-workflow.json` file from this repository.
2. Open your n8n instance and click **Add Workflow**.
3. In the top right corner, click the menu and select **Import from File**, then upload the JSON file.
4. Update the **Credentials**:
   * Add your Gemini API key to the AI Agent node.
   * Add your LinkedIn Client ID and Secret to the LinkedIn node and authenticate.
5. (Optional) Edit the AI Agent prompt to change the topic from Oracle to your preferred niche.
6. Activate the workflow!

## 📸 Workflow Architecture
<img width="1691" height="852" alt="image" src="https://github.com/user-attachments/assets/1eb123bd-de1c-43ca-9ca9-ff8731c99067" />
