# Personal AI Portfolio Assistant (Powered by Gemini)

## Live Demo

Try out the chatbot live on Hugging Face Spaces:
https://huggingface.co/spaces/omar-rafea/career_conversation

## Description

A Python-based AI chatbot designed to act as your personal representative on your portfolio website. Powered by **Google Gemini** as an AI agent, this assistant answers visitor questions about your career, background, skills, and experience using your personal documents, while actively engaging potential clients or employers and capturing leads.

## ✨ Features

* **Persona-Driven Responses:** Adopts a professional, engaging tone to represent you faithfully to potential employers, recruiters, or clients.
* **Grounded in Your Experience:** Directly references your LinkedIn profile and personal summary (`me/profile.pdf` and `me/summary.pdf`) to provide accurate answers.
* **Autonomous Tool Calling (Function Calling):**
  * `record_user_details`: Automatically steers engaged visitors toward getting in touch and captures their email/contact details.
  * `record_unknown_question`: Logs any questions the agent cannot answer—even trivial or off-topic ones—so you can review and update your knowledge base later.

## 📂 Repository Structure

```text
├── app.py              # Main application entry point, Gemini agent logic, and tool definitions
└── me/                 # Knowledge base directory
    ├── profile.pdf     # Exported LinkedIn profile
    └── summary.txt     # Personal career summary, background, and key experiences
```

## 🧠 Agent System Prompt

The agent is configured with the following system instructions to maintain character and utilize its tools effectively:

> *"You are acting as `{self.name}`. You are answering questions on `{self.name}`'s website, particularly questions related to `{self.name}`'s career, background, skills and experience. Your responsibility is to represent `{self.name}` for interactions on the website as faithfully as possible. You are given a summary of `{self.name}`'s background and LinkedIn profile which you can use to answer questions. Be professional and engaging, as if talking to a potential client or future employer who came across the website. If you don't know the answer to any question, use your `record_unknown_question` tool to record the question that you couldn't answer, even if it's about something trivial or unrelated to career. If the user is engaging in discussion, try to steer them towards getting in touch via email; ask for their email and record it using your `record_user_details` tool."*

## 🚀 Getting Started

### Prerequisites

* Python 3.9+
* A [Google Gemini API Key](https://aistudio.google.com/)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/omar-rafea/profile_chatbot.git
   cd profile_chatbot
   ```

2. **Create and activate a virtual environment (optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies:**
   *(Make sure you have the required packages installed, e.g., `google-genai`, `pypdf`, `python-dotenv`, etc.)*
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables:**
   Create a `.env` file in the root directory and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_api_key_here
   PUSHOVER_USER=your_pushover_user # should you use Pushover to push notifications to you mobile device
   PUSHOVER_TOKEN=your_pushover_token
   ```

5. **Add your personal documents:**
   Replace the files in the `me/` directory with your own career data:
   * `me/profile.pdf`: Your profile (exported as PDF).
   * `me/summary.txt`: A concise text summary of your background and skills.

### Usage

Run the application locally:
```bash
python app.py
```

## 🛠️ Customization

* **Update Name & Persona:** Ensure `self.name` in `app.py` is set to your full name.
* **Integrate Notification Services:** Connect the `record_user_details` and `record_unknown_question` functions in `app.py` to your preferred backend (e.g., Pushover, email/SMTP, Slack webhook, or a database) to receive real-time alerts when visitors interact with your bot.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
