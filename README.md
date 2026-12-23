# ⚡ Day 01 — Email Automation Using n8n

<p align="center">
  <img src="https://img.shields.io/badge/Day-01-6366F1?style=for-the-badge" alt="Day 01">
  <img src="https://img.shields.io/badge/Workflow-Email%20Automation-06B6D4?style=for-the-badge" alt="Email Automation">
  <img src="https://img.shields.io/badge/Platform-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n">
  <img src="https://img.shields.io/badge/Integration-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  <img src="https://img.shields.io/badge/Auth-OAuth2-3B82F6?style=for-the-badge" alt="OAuth2">
</p>

<p align="center">
  <b>Automating email delivery with a two-node n8n workflow — Manual Trigger + Gmail.</b>
</p>

---

## 📌 Overview

This project is **Day 1** of my four-day practical learning journey in **Agentic AI and n8n Workflow Automation**.

It focuses on the fundamentals of workflow automation by building an automated email-sending workflow using **n8n** and **Gmail**. Two connected nodes replace the manual task of composing and sending an email every time.

### 🔎 Quick Facts

| | |
|---|---|
| 📦 **Project** | Day 1 Email Send Workflow |
| ⚙️ **Platform** | n8n |
| 📧 **Integration** | Gmail |
| ▶️ **Trigger** | Manual Trigger |
| 🧩 **Workflow Type** | Basic Workflow Automation |
| 🔐 **Authentication** | Gmail OAuth2 |

---

## 🎯 Objectives

- 🧠 Understand the fundamentals of n8n workflow automation
- 🔗 Learn how nodes work and communicate with each other
- ▶️ Understand the purpose of a Manual Trigger
- 🔐 Connect Gmail with n8n using OAuth2 authentication
- 📧 Configure automated email delivery
- ✅ Execute and verify a workflow

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| ⚡ **n8n** | Workflow automation platform |
| 📧 **Gmail** | Email delivery service |
| 🔐 **OAuth2** | Gmail account authentication |
| ▶️ **Manual Trigger** | Starts workflow execution |
| 📄 **JSON** | Workflow export and configuration |

---

## ⚙️ Workflow Architecture

```text
┌──────────────────────┐
│    Manual Trigger    │
│                      │
│   Execute Workflow   │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│      Gmail Node      │
│                      │
│    Send a Message    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    Email Delivered   │
│                      │
│   Recipient's Inbox  │
└──────────────────────┘
```

---

## 🔄 Workflow Implementation

### 1️⃣ Manual Trigger Node

**Node Name:** `When clicking 'Execute workflow'`

**Purpose:** Starts the workflow manually when the user clicks the **Execute Workflow** button in n8n.

**How it works:**

- Waits for manual execution
- Starts the workflow when triggered
- Passes execution to the connected Gmail node

### 2️⃣ Gmail — Send a Message Node

**Node Name:** `Send a message`

**Purpose:** Sends an email automatically through the connected Gmail account.

**Configuration:**

| Parameter | Configuration |
|---|---|
| Operation | Send a Message |
| Recipient | Configured Gmail address |
| Subject | Introduction from Lalith |
| Email Type | Plain Text |
| Authentication | Gmail OAuth2 |

**Email Content:**

```text
Hello,

I hope you're having a great day!

My name is Lalith, and I wanted to reach out directly
to share a quick update with you.

I've put together the key details for your review,
and I would love to hear your thoughts.

Please feel free to reply if you have any questions
or need more information.

Warm regards,
Lalith
```

---

## 🚦 Workflow Execution Process

1. Open the workflow in n8n.
2. Configure the Gmail OAuth2 credentials.
3. Verify the recipient email address.
4. Check the subject and message content.
5. Click **Execute Workflow**.
6. The Manual Trigger starts the workflow.
7. The Gmail node processes the email.
8. Verify the execution result and email delivery.

---

## 📸 Screenshots

### 🧩 Workflow Overview

<div align="center">
  <img width="1482" height="662" alt="Workflow Overview" src="https://github.com/user-attachments/assets/a2026c13-a808-4327-9a19-69d9b28e93de" />
</div>

<br>

### 📧 Gmail Node Configuration

<div align="center">
  <img width="915" height="757" alt="Gmail Node Configuration" src="https://github.com/user-attachments/assets/f719e9dc-63f5-483e-b9db-378b9efbb3e6" />
</div>

<br>

### ✅ Successful Execution

https://github.com/user-attachments/assets/b01ede2e-6552-4038-916f-8963a0592b29

---

## 📚 Key Concepts Learned

- Introduction to workflow automation
- Understanding nodes and connections in n8n
- Manual workflow execution
- Gmail integration
- OAuth2 authentication
- Automated email delivery
- Workflow execution monitoring

---

## 💡 Learning Outcome

Successfully designed a basic email automation workflow using n8n by integrating a Manual Trigger with Gmail.

This practical exercise provided an understanding of how automation platforms connect different services and execute tasks through a sequence of connected nodes.

---

## 👨‍🏫 Training Credits

| Role | Name |
|---|---|
| 🎓 **Trainer** | Santhosh NC |
| 🤖 **AI Learning Assistant** | Sam |

This implementation is part of my four-day practical learning journey in **Agentic AI and n8n Workflow Automation**.

---

## 🚀 What's Next?

### Day 02 — n8n Workflow Fundamentals and Practical Automation

Continue exploring workflow automation, node integrations, data handling, and more advanced automation concepts.

---

## 👨‍💻 Developer

<div align="center">

### ⚡ Lalith Krish

**AI & Data Science Engineer**

*Building intelligent systems • AI applications • Geospatial intelligence • Data-driven solutions*

<br>

<a href="mailto:lalithkrish2006@gmail.com">
  <img src="https://img.shields.io/badge/📧%20Email-lalithkrish2006%40gmail.com-EA4335?style=for-the-badge" alt="Email">
</a>
<a href="https://www.linkedin.com/in/lalithkrish-data/">
  <img src="https://img.shields.io/badge/LinkedIn-Lalith%20Krish-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
</a>
<a href="https://github.com/Lalithkrish06">
  <img src="https://img.shields.io/badge/GitHub-Lalithkrish06-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
</a>
<a href="https://lalithkrish.dev/">
  <img src="https://img.shields.io/badge/🌐%20Portfolio-lalithkrish.dev-000000?style=for-the-badge" alt="Portfolio">
</a>

</div>

---

## ⭐ Support the Project

If you find this project useful or inspiring:

⭐ Star the repository<br>
🍴 Fork the project<br>
🐛 Report issues<br>
💡 Suggest improvements<br>
📢 Share the project

Your support helps the project grow. 🚀

---

<div align="center">

### ⚡ Day 01 — Email Automation Using n8n

**Learn. Build. Automate.**

Built with ❤️ using n8n, Gmail & OAuth2.

⭐ **Thanks for visiting!** ⭐

</div>
