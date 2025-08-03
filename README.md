# 🤖 Customer Support Chatbot using Dialogflow, Streamlit, and Ngrok

This project is an AI-powered **Customer Support Chatbot** that interacts with users through a web interface built in Streamlit and powered by Google's Dialogflow for Natural Language Understanding (NLU). It supports conversational responses, making it ideal for automating customer service tasks.

---

## 🚀 Key Features

- 🔗 Integrated with **Dialogflow CX** for intent recognition and fulfillment
- 🧠 Supports training with custom customer support data
- 🌐 Live chat UI powered by **Streamlit**
- 🌍 Accessible externally using **ngrok**
- 🗂 Built and tested entirely in **Google Colab**

---

## 🧱 Project Structure

| File | Description |
|------|-------------|
| `dialogflow_setup.ipynb` | Sets up and trains the Dialogflow agent with your CSV data |
| `app_code.ipynb`         | Backend logic for connecting to Dialogflow and handling responses |
| `streamlit_ui.ipynb`     | Streamlit interface to interact with the chatbot |
| `chatbot_project.zip`    | Zipped version of all notebooks for easy sharing |
| `requirements.txt`       | Required Python libraries |
| `README.md`              | Project documentation |

---

## 🛠 How to Run the Chatbot (Colab)

1. Upload the notebooks to Google Colab.
2. Make sure your Dialogflow JSON key is uploaded (e.g., `customersupportbot-xxxx.json`).
3. Follow the steps in:
   - `dialogflow_setup.ipynb` to configure and upload data to Dialogflow.
   - `app_code.ipynb` to build the backend logic.
   - `streamlit_ui.ipynb` to launch the chatbot UI.
4. Use **ngrok** to expose your Streamlit app to the web.

---

## 🌐 Deployment Notes

- Requires an **Ngrok Authtoken** (free account): [Get Authtoken](https://dashboard.ngrok.com/get-started/your-authtoken)
- Dialogflow must be set up and connected using a valid **service account key JSON**.
- Internet access required while using Streamlit + Ngrok in Colab.

---

## 📦 Requirements

Install the required libraries (if not already available):

```bash
pip install streamlit pyngrok pandas google-cloud-dialogflow
