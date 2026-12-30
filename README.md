# ShopPilot AI – AI-Powered E-commerce Customer Support Assistant
Demo Link: https://shoppilot-ai-xnqm4wdj5swdcawprbfpgd.streamlit.app/

ShopPilot AI is an intelligent customer support chatbot developed for **UrbanCart**, a fictional e-commerce store. It helps customers explore products, check availability, find products within their budget, and get quick answers to inventory-related queries.

## Key Features

- **AI-Powered Customer Support:** Uses Google's Gemini API to generate friendly and context-aware responses.
- **Product Search:** Finds relevant products based on customer queries.
- **Category-Based Filtering:** Retrieves products across categories such as Footwear, Clothing, Accessories, and Electronics.
- **Budget-Based Recommendations:** Displays products within a specified price range.
- **Inventory Awareness:** Provides product prices and stock availability.
- **Multiple Query Handling:** Processes multiple customer questions in a single message.
- **Interactive Interface:** Built using Streamlit for a simple and user-friendly experience.

## Tech Stack

- **Programming Language:** Python
- **Frontend:** Streamlit
- **AI Model:** Google Gemini
- **Data Processing:** Pandas
- **Data Visualization:** Plotly

## Project Structure

```text
ShopPilot-AI/
│
├── app.py
├── requirements.txt
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/bhavpreetsingh/ShopPilot-AI.git
cd ShopPilot-AI
```

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

3. Configure your Gemini API key using Streamlit Secrets:

Create a `.streamlit/secrets.toml` file:

```toml
GEMINI_API_KEY = "your_api_key_here"
```

4. Run the application:

```bash
streamlit run app.py
```

## Environment Variables

The application requires a valid Google Gemini API key.

For deployment on Streamlit Community Cloud, add the API key under **App Settings → Secrets**.

Never commit API keys or other sensitive credentials to GitHub.

## Future Improvements

- Integration with a real e-commerce database.
- Order tracking and customer-specific assistance.
- Improved product recommendation capabilities.
- Persistent chat history and customer context.

---

**ShopPilot AI** – Making e-commerce customer support smarter, faster, and more accessible.
