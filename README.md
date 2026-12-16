# canius-legal-automation-showcase
Legal automation system – architecture &amp; features

# ⚖️ Canius Legal Automation System (Showcase)

> **⚠️ Note:** This repository serves as a **portfolio showcase**. The source code is proprietary and not publicly available. This document demonstrates the architectural decisions, features, and UI/UX design of the system.

---

## 📖 Overview

**Canius Legal** is a next-generation Law Practice Management & ERP solution designed to streamline the complex workflows of modern law firms.

Unlike traditional legal software, Canius Legal unifies **Case Management**, **Advanced Document Management (DMS)**, and **Financial Accounting** into a single, cohesive operating system. It leverages **HTMX** to provide a fast, SPA-like experience without the complexity of frontend frameworks.

---

## 🚀 Key Features

### 💰 1. Legal Accounting & Finance (ERP)

A fully integrated financial module tailored for legal operations:

* **Current Accounts (Cari Hesap):** Real-time tracking of client and vendor ledgers. Supports multi-currency tracking and automated balance calculations.
* **Invoicing:** Generation of professional service invoices and legal receipts.
* **Expense Management:** Association of expenses (court fees, travel, expertise) directly with Case Files for accurate billing.
* **Profitability Analysis:** Dashboard for monitoring firm revenue and case-based profitability.

### 📂 2. Intelligent Document Management (DMS)

* **Drive-Like Experience:** A familiar file browser interface featuring "My Drive", "Recent", and hierarchical folder navigation.
* **Automated Structuring:** Files are automatically sorted into folders based on **Project/Case Codes** (e.g., `2025/001`), keeping the archive permanently organized.
* **Drag & Drop:** Seamless upload experience using HTMX and AJAX.

### 🔍 3. OCR & Deep Search

* **Content Indexing:** The system uses OCR (Optical Character Recognition) to index scanned PDFs and images.
* **Smart Search:** Users can search for text *inside* documents.
* **Visual Feedback:** Search results display a **"✨ Content Match"** badge if the keyword is found within the file's content, not just the title.

### 🌳 4. Hierarchical Case Tree

* **Visual Case Mapping:** A collapsible tree view representing the relationship between Main Cases, Sub-Cases, and attached files.
* **Quick Actions:** Context menus allow users to preview, download, or edit items directly from the tree view.

### 👁️ 5. Built-in File Preview

* **UYAP (UDF) Engine:** Native rendering of Turkish Judiciary Network (`.udf`) files in the browser without external software.
* **Universal Viewer:** Instant preview for Office (`.docx`, `.xlsx`) and PDF documents.

### 🔗 6. Integrations

Canius connects to the firm's existing systems so data is entered once and stays consistent:

* **Microsoft Dynamics 365** (OData v4) for client and matter data synchronization.
* **SharePoint / Microsoft Graph** for document storage and access.
* **QNB Finansbank API** for bank transactions.
* **Kolay İK** for HR data.
* **Active Directory / Entra ID SSO** for sign-in and user management.
* Duplicate-record and data-inconsistency issues across these integrations were identified and resolved.
* 12,000+ existing case records were migrated into the system.

### 🧾 7. Approval Workflows & Security

* **3-stage invoice approval** flow integrated with the finance module.
* **Role-based access control (RBAC)** and **audit logging** for sensitive legal and financial data.

### 🤖 8. On-Premise AI

* An **offline, internal document Q&A tool** built on OCR + **Qdrant** (vector search) + **Ollama** (local LLM), so confidential documents never leave the firm's network.
* AI agent connections to business workflows with **n8n**, LLM APIs and **MCP**.

---

## 🏗️ Technical Stack

This project was built with a focus on performance, data integrity, and developer productivity.

| Component | Technology | Description |
| --- | --- | --- |
| **Backend** | Python / Django | Core logic, ORM, and security. |
| **Frontend** | HTMX / Bootstrap 5 | Dynamic interactions with server-side rendering. |
| **Database** | PostgreSQL | Robust relational data storage. |
| **Async Tasks** | Celery & Redis | Handling heavy OCR tasks and email notifications. |
| **OCR Engine** | Tesseract / Textract | Text extraction from scanned documents. |
| **Storage** | S3 Compatible / Local | Scalable media storage handling. |
| **Integrations** | Dynamics 365 (OData), Microsoft Graph, Bank & HR APIs | Data synchronization with existing firm systems. |
| **Identity** | Active Directory / Entra ID | Single sign-on and user management. |
| **AI** | Ollama / Qdrant / n8n | Local LLM, vector search and workflow automation. |

---

## 📸 Gallery
<img width="1917" height="906" alt="image" src="https://github.com/user-attachments/assets/6d0a2b76-5787-4a0b-93c5-f4b82661a6cc" />
<img width="1892" height="901" alt="image" src="https://github.com/user-attachments/assets/05abe676-b0ab-412f-9288-89393d29dc78" />
<img width="1905" height="898" alt="image" src="https://github.com/user-attachments/assets/2b644593-9757-4fbe-9343-c88b4d37855c" />
<img width="1906" height="902" alt="image" src="https://github.com/user-attachments/assets/738df4c9-e37e-4aaf-9534-ce392f09ff0b" />


<img width="1911" height="909" alt="image" src="https://github.com/user-attachments/assets/4fa9ca86-0e0c-491a-88a7-ae5144f3a3ee" />
<img width="1911" height="906" alt="image" src="https://github.com/user-attachments/assets/4c36dee1-c6ef-42c9-bbb5-a58ee5dff4a0" />
<img width="1899" height="900" alt="image" src="https://github.com/user-attachments/assets/23aea568-e8a8-467e-8120-31491220066b" />
<img width="1896" height="898" alt="image" src="https://github.com/user-attachments/assets/823f53b5-fba6-405e-ac45-965309aa1a7a" />
<img width="1889" height="911" alt="image" src="https://github.com/user-attachments/assets/adf61753-4358-457b-9cb9-5644ce3c4bc5" />
<img width="1896" height="898" alt="image" src="https://github.com/user-attachments/assets/2ac16654-ac21-4318-bf5c-81b300d42137" />


### 1. The Drive Interface

*<img width="1905" height="899" alt="image" src="https://github.com/user-attachments/assets/6614b0bd-01e9-439e-8644-a565ee1c39ad" />*

### 2. Financial Dashboard & Invoicing

*<img width="1910" height="906" alt="image" src="https://github.com/user-attachments/assets/99e25684-da1e-4700-85d5-9bf448a0f982" />*
*<img width="1895" height="900" alt="image" src="https://github.com/user-attachments/assets/551a00b4-6b58-497f-ba25-221dda08c364" />*
<img width="1897" height="893" alt="image" src="https://github.com/user-attachments/assets/6fa65e60-fb63-4145-8226-247f9c406592" />

<img width="1896" height="891" alt="image" src="https://github.com/user-attachments/assets/3c7aea06-00f9-4375-b603-ca163eaa7b21" />
<img width="1898" height="895" alt="image" src="https://github.com/user-attachments/assets/f8a869d7-db24-4471-addc-475fae849868" />


### 3. Hierarchical Case Tree

*<img width="1914" height="909" alt="image" src="https://github.com/user-attachments/assets/d255b584-2188-4ea0-9eba-e1f1244cc89e" />*

### 4. OCR Search Capabilities

*<img width="1906" height="906" alt="image" src="https://github.com/user-attachments/assets/d245228b-6c2f-480e-b961-bcd1df889886" />*

---

## 📬 Contact

If you are interested in the technical details of this project or would like to discuss a potential collaboration, please feel free to reach out.

**Can Akgun**

* LinkedIn: [linkedin.com/in/can-akgunn](https://www.linkedin.com/in/can-akgunn)
* Email: mhmtcn53xx@gmail.com

---

*© 2025 Canius Legal Automation. All Rights Reserved.*
