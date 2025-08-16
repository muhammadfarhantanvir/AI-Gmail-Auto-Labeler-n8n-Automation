# SmartInbox-AI: AI-Powered Gmail Auto Labeler

Organizing your inbox shouldn’t feel like a full-time job.  
SmartInbox-AI is an intelligent workflow that uses Large Language Models (LLMs) to automatically analyze and categorize incoming Gmail messages — saving hours of manual triage and making sure critical emails never get lost.

## ✨ Features

- **🔍 AI-Powered Categorization** → Uses LLMs to classify emails based on subject & body.
- **📨 Smart Labeling** → Automatically applies labels like: Invoice, Urgent, Proposal, Job Update, Spam, Event Invite, etc.
- **⚡ Optimized Workflow** → Processes only unlabeled emails → reduces AI costs by 100% compared to default Gmail trigger methods.
- **📊 Customizable** → Add your own labels & definitions easily.
- **⏱ Scheduled Processing** → Polls Gmail every 2 mins (default) to keep inbox updated in real time.

## 🔧 Tech Stack

- Gmail API (message retrieval & labeling)
- Python (workflow orchestration)
- LLM (Ollama / OpenAI / HuggingFace) for natural language analysis
- Automation Framework (n8n / custom workflow engine)

## ⚙️ How It Works

1. Fetches new Gmail messages on schedule.
2. Filters emails → only those without labels are processed.
3. Passes email subject + body to AI model.
4. AI predicts the correct label.
5. Workflow applies labels back to Gmail automatically.

![Workflow Diagram](email.png)

## 🏢 Real-World Impact

- ✔️ **Productivity Boost** → No more wasted time sorting through spam, receipts, or job updates.
- ✔️ **Cost-Effective** → Processes only necessary emails → big savings on AI calls.
- ✔️ **Scalable** → Works for personal inboxes and enterprise teams.
- ✔️ **Peace of Mind** → Never miss urgent or business-critical communications.

## 🚀 Setup Instructions

1. Clone the repo:
   ```
   git clone https://github.com/muhammadfarhantanvir/AI-Gmail-Auto-Labeler-n8n-Automation.git
   cd SmartInbox-AI
   ```

2. Configure your Gmail API credentials (OAuth2).

3. Set up your preferred AI model (Ollama / OpenAI API key / HuggingFace).

4. Define your custom labels in `config.yaml`.

5. Run the workflow:
   ```
   AI-Gmail-Auto-Labeler.json
   ```

## 📌 Example Labels

- Newsletter
- Inquiry
- Invoice
- Proposal
- Action Required
- Follow-up Reminder
- Task
- Personal
- Urgent
- Bank
- Job Update
- Spam/Junk
- Social/Networking
- Receipt
- Event Invite
- Subscription Renewal
- System Notification

## 🤝 Contributing

PRs are welcome 🎉! Feel free to add new features, label definitions, or integrations.

## 📬 Contact

- 👤 Muhammad Farhan Tanvir
- 🌐 [Portfolio Website](https://farhan-ai-insights.lovable.app/) | [LinkedIn](https://www.linkedin.com/in/muhammad-farhan-tanvir) | [GitHub](https://github.com/muhammadfarhantanvir)

🔥 This project shows how AI can make daily workflows smarter, leaner, and stress-free.