# ShopPilot-AI
# app.py:
%%writefile app.py

import os
import re
import streamlit as st
import pandas as pd
import plotly.express as px
from google import genai

# -----------------------------------
# PAGE CONFIGURATION
# -----------------------------------

st.set_page_config(
    page_title="ShopPilot AI",
    page_icon="🛍️",
    layout="wide"
)

# -----------------------------------
# GEMINI CONNECTION
# -----------------------------------

api_key = os.getenv("GEMINI_API_KEY")

if not api_key:
    st.error("Gemini API key not configured.")
    st.stop()

client = genai.Client(api_key=api_key)
MODEL = "gemini-3.5-flash-lite"

# -----------------------------------
# DATABASE
# -----------------------------------

products = [
    {"product_id":"P101","name":"Classic White Sneakers","category":"Footwear","price":2499,"stock":25,"description":"Minimal white everyday sneakers"},
    {"product_id":"P102","name":"Running Pro Shoes","category":"Footwear","price":3499,"stock":12,"description":"Lightweight running shoes with cushioned soles"},
    {"product_id":"P103","name":"Oversized Cotton T-Shirt","category":"Clothing","price":799,"stock":50,"description":"Comfortable oversized 100% cotton t-shirt"},
    {"product_id":"P104","name":"Slim Fit Jeans","category":"Clothing","price":1799,"stock":18,"description":"Blue slim fit denim jeans"},
    {"product_id":"P105","name":"Leather Wallet","category":"Accessories","price":999,"stock":30,"description":"Compact genuine leather wallet"},
    {"product_id":"P106","name":"Smart Watch","category":"Electronics","price":4999,"stock":8,"description":"Smart watch with fitness tracking"},
    {"product_id":"P107","name":"Wireless Earbuds","category":"Electronics","price":2299,"stock":20,"description":"Bluetooth earbuds with noise cancellation"},
    {"product_id":"P108","name":"Travel Backpack","category":"Accessories","price":1599,"stock":15,"description":"Water-resistant backpack with laptop compartment"},
    {"product_id":"P109","name":"Women's Running Shoes","category":"Footwear","price":2999,"stock":22,"description":"Lightweight athletic shoes"},
    {"product_id":"P110","name":"Hooded Sweatshirt","category":"Clothing","price":1499,"stock":3,"description":"Warm fleece-lined hoodie"}
]

customers = [
    {"customer_id":"C101","name":"Rahul","city":"Bangalore","segment":"Regular"},
    {"customer_id":"C102","name":"Priya","city":"Mumbai","segment":"Premium"},
    {"customer_id":"C103","name":"Arjun","city":"Delhi","segment":"New"},
    {"customer_id":"C104","name":"Sneha","city":"Pune","segment":"Regular"},
    {"customer_id":"C105","name":"Karan","city":"Hyderabad","segment":"Premium"},
    {"customer_id":"C106","name":"Ananya","city":"Bangalore","segment":"New"},
    {"customer_id":"C107","name":"Rohan","city":"Chennai","segment":"Regular"},
    {"customer_id":"C108","name":"Meera","city":"Mumbai","segment":"Premium"}
]

orders = [
    {"order_id":"O101","customer_id":"C101","product_id":"P103","quantity":2,"status":"Delivered","amount":1598},
    {"order_id":"O102","customer_id":"C102","product_id":"P106","quantity":1,"status":"Delivered","amount":4999},
    {"order_id":"O103","customer_id":"C103","product_id":"P101","quantity":1,"status":"Shipped","amount":2499},
    {"order_id":"O104","customer_id":"C104","product_id":"P104","quantity":1,"status":"Delivered","amount":1799},
    {"order_id":"O105","customer_id":"C105","product_id":"P107","quantity":1,"status":"Delivered","amount":2299},
    {"order_id":"O106","customer_id":"C106","product_id":"P108","quantity":1,"status":"Processing","amount":1599},
    {"order_id":"O107","customer_id":"C107","product_id":"P102","quantity":1,"status":"Delivered","amount":3499},
    {"order_id":"O108","customer_id":"C108","product_id":"P105","quantity":2,"status":"Delivered","amount":1998}
]

abandoned_carts = [
    {"cart_id":"AC101","customer_id":"C101","product_id":"P102","quantity":1,"cart_value":3499,"hours_since_abandonment":2},
    {"cart_id":"AC102","customer_id":"C102","product_id":"P104","quantity":1,"cart_value":1799,"hours_since_abandonment":5},
    {"cart_id":"AC103","customer_id":"C103","product_id":"P106","quantity":1,"cart_value":4999,"hours_since_abandonment":12},
    {"cart_id":"AC104","customer_id":"C104","product_id":"P103","quantity":2,"cart_value":1598,"hours_since_abandonment":1},
    {"cart_id":"AC105","customer_id":"C105","product_id":"P108","quantity":1,"cart_value":1599,"hours_since_abandonment":24},
    {"cart_id":"AC106","customer_id":"C106","product_id":"P109","quantity":1,"cart_value":2999,"hours_since_abandonment":3}
]

products_df = pd.DataFrame(products)
customers_df = pd.DataFrame(customers)
orders_df = pd.DataFrame(orders)
carts_df = pd.DataFrame(abandoned_carts)

# -----------------------------------
# PRODUCT SEARCH
# -----------------------------------


def search_products(query):
    import re
    query = query.lower().strip()

    if not query:
        return products_df.iloc[0:0]

    # Remove generic conversational and ecommerce words
    stopwords = {
        "do", "does", "you", "your", "we", "our", "i",
        "the", "a", "an", "is", "are", "have", "has",
        "any", "some", "currently", "available", "sell",
        "selling", "show", "find", "get", "give", "me",
        "please", "can", "could", "would", "what", "which",
        "with", "for", "from", "in", "on", "at", "to",
        "and", "or", "if", "not", "there", "store",
        "products", "product", "items", "item",
        "recommend", "recommendation", "alternative",
        "alternatives", "useful", "options", "option",
        "under", "below", "less", "than"
    }

    # Extract meaningful search terms
    terms = re.findall(r"[a-z0-9]+", query)

    terms = [
        term for term in terms
        if len(term) > 2
        and term not in stopwords
        and not term.isdigit()
    ]

    # Normalize category-related keywords
    synonyms = {
    "electronic": "electronics",
    "shoe": "shoes",
    "cloth": "clothing",
    "accessory": "accessories"
    }

    terms = [synonyms.get(term, term) for term in terms]
    results = products_df.copy()

    # Match against actual product information
    searchable = (
        results["name"].fillna("").str.lower() + " " +
        results["category"].fillna("").str.lower() + " " +
        results["description"].fillna("").str.lower()
    )

    # Calculate relevance scores
    scores = []

    for text in searchable:
        score = sum(
            1 for term in set(terms)
            if re.search(r"\b" + re.escape(term) + r"\b", text)
        )
        scores.append(score)

    results["_relevance"] = scores

    # Keep only products with meaningful keyword matches
    if terms:
        results = results[results["_relevance"] > 0]

    # Apply price filter without ignoring keyword relevance
    price_match = re.search(
        r"(?:under|below|less than)\s*₹?\s*([\d,]+)",
        query
    )

    if price_match:
        max_price = int(
            price_match.group(1).replace(",", "")
        )
        results = results[results["price"] < max_price]

    # Most relevant products first
    results = results.sort_values(
        by="_relevance",
        ascending=False
    )

    return results.drop(columns=["_relevance"])


# -----------------------------------
# CUSTOMER SUPPORT
# -----------------------------------


def shopilot_support(question):

    import re

    q = question.lower()
    sections = []
    handled = False

    def format_products(df):
        if len(df) == 0:
            return "No matching products found."

        lines = []

        for _, row in df.iterrows():
            line = f"- {row['name']}: ₹{row['price']:,}"

            if 'stock' in row.index:
                stock = row['stock']

                if stock == 0:
                    line += " (Out of stock)"
                elif stock <= 5:
                    line += f" (Only {stock} left!)"

            lines.append(line)

        return "\n".join(lines)

    # 1. Laptop availability
    if re.search(r'\blaptops?\b', q):
        sections.append(
            "Laptop Availability\n\n"
            "UrbanCart currently does not sell laptops. "
            "We do not have a verified laptop-specific "
            "alternative to recommend."
        )
        handled = True

    # 2. Electronics
    if re.search(
        r'\belectronic(s)?\b|\btech products\b|\belectronic devices\b',
        q
    ):
        electronics = search_products(
            "What electronic products do you currently sell?"
        )

        sections.append(
            "Available Electronics\n" +
            format_products(electronics)
        )
        handled = True

    # 3. Budget-based product searches
    budget_match = re.search(
        r'(?:under|below|less than|within)\s*₹?\s*([\d,]+)\s*(k)?',
        q
    )

    if budget_match:
        amount = int(budget_match.group(1).replace(",", ""))

        if budget_match.group(2):
            amount *= 1000

        budget_products = products_df[
        products_df["price"] < amount
        ].copy()

        sections.append(
            f"Products Under ₹{amount:,}\n" +
            format_products(budget_products)
        )
        handled = True

    # 4. Category-based searches
    categories = {
        "footwear": ["footwear", "shoes", "sneakers"],
        "clothing": ["clothing", "clothes", "apparel"],
        "accessories": ["accessories", "accessory"]
    }

    for category, keywords in categories.items():

        if any(re.search(r'\b' + re.escape(word) + r'\b', q)
               for word in keywords):

            products = search_products(category)

            sections.append(
                f"Available {category.title()}\n" +
                format_products(products)
            )

            handled = True

    # 5. If no known inventory intent is detected,
    # use Gemini for a general customer support response.
    if not handled:

        relevant_products = search_products(question)

        if len(relevant_products) > 0:
            product_context = relevant_products.to_json(
                orient="records",
                indent=2
            )
        else:
            product_context = "NO MATCHING PRODUCTS FOUND."

        prompt = f"""
        You are ShopPilot AI, the customer support assistant
        for UrbanCart.

        CUSTOMER QUESTION:
        {question}

        AVAILABLE INVENTORY:
        {product_context}

        RULES:
        1. Only use supplied inventory information.
        2. Never invent products, prices, stock or features.
        3. Recommend only relevant products.
        4. Be friendly and professional.
        """

        response = client.models.generate_content(
            model="gemini-3.5-flash-lite",
            contents=prompt
        )

        return response.text

    # Combine all independently generated answers
    return (
    "Hello! Thank you for reaching out to UrbanCart.\n\n"
    + "\n\n---\n\n".join(sections)
    + "\n\nPlease let me know if you need any further help!"
    )


# -----------------------------------
# CART DETAILS
# -----------------------------------

def get_cart_details(cart_id):

    cart = carts_df[carts_df["cart_id"] == cart_id]

    if cart.empty:
        return None

    cart = cart.iloc[0]

    customer = customers_df[
        customers_df["customer_id"] == cart["customer_id"]
    ]

    product = products_df[
        products_df["product_id"] == cart["product_id"]
    ]

    if customer.empty or product.empty:
        return None

    customer = customer.iloc[0]
    product = product.iloc[0]

    return {
        "customer_name": customer["name"],
        "customer_city": customer["city"],
        "customer_segment": customer["segment"],
        "product_name": product["name"],
        "product_price": product["price"],
        "product_stock": product["stock"],
        "cart_value": cart["cart_value"],
        "quantity": cart["quantity"],
        "hours_abandoned": cart["hours_since_abandonment"]
    }

# -----------------------------------
# CART RECOVERY
# -----------------------------------

def generate_recovery_message(cart_id):

    details = get_cart_details(cart_id)

    if details is None:
        return "Cart not found."

    if details["product_stock"] == 0:
        return "Product is out of stock. Recovery message not generated."

    hours = details["hours_abandoned"]

    if hours < 3:
        strategy = "Send a gentle and friendly reminder."
    elif hours < 12:
        strategy = "Highlight product benefits and encourage completion."
    elif hours < 24:
        strategy = "Create a stronger but non-pushy reminder."
    else:
        strategy = "Use a re-engagement approach."

    prompt = f"""
    You are ShopPilot AI, an ecommerce marketing assistant.

    CUSTOMER DETAILS:
    Name: {details['customer_name']}
    City: {details['customer_city']}
    Segment: {details['customer_segment']}

    CART DETAILS:
    Product: {details['product_name']}
    Price: Rs. {details['product_price']}
    Quantity: {details['quantity']}
    Cart value: Rs. {details['cart_value']}
    Hours abandoned: {hours}
    Available stock: {details['product_stock']}

    MARKETING STRATEGY:
    {strategy}

    TASK:
    Generate a personalised WhatsApp cart recovery message.

    RULES:
    1. Use a friendly, conversational tone.
    2. Mention the actual product name.
    3. Mention the cart value naturally.
    4. Keep the message concise.
    5. Never invent discounts or offers.
    6. Never claim stock is reserved.
    7. Never create false urgency.
    8. Include a clear call to action.
    9. Do not invent a checkout link.

    Return only the message.
    """

    response = client.models.generate_content(
        model=MODEL, contents=prompt
    )

    return response.text

# -----------------------------------
# MARKETING CAMPAIGN
# -----------------------------------

def generate_campaign(category, audience, objective, channel):

    available_products = products_df[
        products_df["category"].str.lower() == category.lower()
    ]

    if available_products.empty:
        return "No products found in the selected category."

    product_context = available_products.to_json(
        orient="records", indent=2
    )

    prompt = f"""
    You are ShopPilot AI, an ecommerce growth strategist.

    STORE: UrbanCart

    AVAILABLE PRODUCTS:
    {product_context}

    CAMPAIGN DETAILS:
    Category: {category}
    Target audience: {audience}
    Objective: {objective}
    Marketing channel: {channel}

    Generate a marketing campaign containing:

    1. Campaign name
    2. Campaign objective
    3. Target audience insight
    4. Three marketing message variations
    5. Suggested call to action
    6. Three metrics to measure campaign success

    RULES:
    - Only promote products in the provided catalogue.
    - Never invent discounts or offers.
    - Keep messages suitable for the selected channel.
    - Make the campaign actionable and business-oriented.
    - Do not invent performance statistics.

    Present the response in a structured format.
    """

    response = client.models.generate_content(
        model=MODEL, contents=prompt
    )

    return response.text

# -----------------------------------
# APPLICATION DESIGN
# -----------------------------------

st.title("🛍️ ShopPilot AI")
st.caption("AI-powered Ecommerce Operations Assistant | UrbanCart")

st.info(
    "Demo application using synthetic UrbanCart data. "
    "Business metrics are illustrative, not live store performance."
)

page = st.sidebar.radio(
    "NAVIGATION",
    [
        "Overview",
        "Customer Support",
        "Cart Recovery",
        "Marketing Studio",
        "Analytics"
    ]
)

# -----------------------------------
# OVERVIEW
# -----------------------------------

if page == "Overview":

    st.header("Business Overview")

    col1, col2, col3, col4 = st.columns(4)

    col1.metric("Total Revenue", f"₹{orders_df['amount'].sum():,}")
    col2.metric("Total Orders", len(orders_df))
    col3.metric("Abandoned Carts", len(carts_df))
    col4.metric("Lost Cart Value", f"₹{carts_df['cart_value'].sum():,}")

    st.subheader("Recent Orders")
    st.dataframe(orders_df, use_container_width=True)

    st.subheader("Product Catalogue")
    st.dataframe(products_df, use_container_width=True)

# -----------------------------------
# CUSTOMER SUPPORT
# -----------------------------------

elif page == "Customer Support":

    st.header("🤖 AI Customer Support")

    question = st.text_area(
        "Enter customer question",
        placeholder="Do you have running shoes under ₹3000?"
    )

    if st.button("Generate Response"):

        if not question.strip():
            st.warning("Please enter a question.")
        else:
            with st.spinner("ShopPilot AI is thinking..."):
                try:
                    answer = shopilot_support(question)
                    st.success("Response generated!")
                    st.markdown(answer)
                except Exception as e:
                    st.error(f"AI request failed: {e}")

# -----------------------------------
# CART RECOVERY
# -----------------------------------

elif page == "Cart Recovery":

    st.header("🛒 Abandoned Cart Recovery")

    cart_id = st.selectbox(
        "Select abandoned cart",
        carts_df["cart_id"].tolist()
    )

    details = get_cart_details(cart_id)

    st.subheader("Customer and Cart Details")

    col1, col2 = st.columns(2)

    with col1:
        st.write("**Customer:**", details["customer_name"])
        st.write("**City:**", details["customer_city"])
        st.write("**Segment:**", details["customer_segment"])

    with col2:
        st.write("**Product:**", details["product_name"])
        st.write("**Cart Value:**", f"₹{details['cart_value']:,}")
        st.write("**Hours Abandoned:**", details["hours_abandoned"])

    if st.button("Generate Recovery Message"):

        with st.spinner("Generating personalised message..."):
            try:
                message = generate_recovery_message(cart_id)
                st.success("Recovery message generated!")
                st.text_area(
                    "WhatsApp Message",
                    value=message,
                    height=180
                )
            except Exception as e:
                st.error(f"AI request failed: {e}")

# -----------------------------------
# MARKETING STUDIO
# -----------------------------------

elif page == "Marketing Studio":

    st.header("📢 AI Marketing Campaign Generator")

    category = st.selectbox(
        "Product Category",
        sorted(products_df["category"].unique())
    )

    audience = st.selectbox(
        "Target Audience",
        ["New Customers", "Regular Customers", "Premium Customers", "All Customers"]
    )

    objective = st.selectbox(
        "Campaign Objective",
        ["Increase Sales", "Brand Awareness", "Product Discovery", "Customer Retention"]
    )

    channel = st.selectbox(
        "Marketing Channel",
        ["Instagram", "WhatsApp", "Email", "Facebook"]
    )

    if st.button("Generate Campaign"):

        with st.spinner("Creating marketing campaign..."):
            try:
                campaign = generate_campaign(
                    category, audience, objective, channel
                )
                st.success("Campaign generated!")
                st.markdown(campaign)
            except Exception as e:
                st.error(f"AI request failed: {e}")

# -----------------------------------
# ANALYTICS
# -----------------------------------

elif page == "Analytics":

    st.header("📊 Business Analytics")

    total_revenue = orders_df["amount"].sum()
    total_cart_value = carts_df["cart_value"].sum()

    col1, col2, col3, col4 = st.columns(4)

    col1.metric("Revenue", f"₹{total_revenue:,}")
    col2.metric("Average Order Value", f"₹{total_revenue / len(orders_df):,.2f}")
    col3.metric("Abandoned Cart Value", f"₹{total_cart_value:,}")
    col4.metric("Average Cart Value", f"₹{total_cart_value / len(carts_df):,.2f}")

    cart_analysis = carts_df.merge(
        products_df[["product_id", "name", "category"]],
        on="product_id"
    )

    category_analysis = cart_analysis.groupby(
        "category"
    ).agg(
        abandoned_carts=("cart_id", "count"),
        lost_cart_value=("cart_value", "sum")
    ).reset_index()

    st.subheader("Abandoned Cart Value by Category")

    fig1 = px.bar(
        category_analysis,
        x="category",
        y="lost_cart_value",
        color="category",
        title="Lost Cart Value by Product Category"
    )

    st.plotly_chart(fig1, use_container_width=True)

    def get_abandonment_bucket(hours):
        if hours < 3:
            return "0–3 Hours"
        elif hours < 12:
            return "3–12 Hours"
        elif hours < 24:
            return "12–24 Hours"
        return "24+ Hours"

    timing_data = carts_df.copy()

    timing_data["abandonment_bucket"] = (
        timing_data["hours_since_abandonment"].apply(
            get_abandonment_bucket
        )
    )

    timing_analysis = timing_data.groupby(
        "abandonment_bucket"
    ).agg(
        cart_count=("cart_id", "count"),
        cart_value=("cart_value", "sum")
    ).reset_index()

    st.subheader("Abandoned Carts by Time")

    fig2 = px.bar(
        timing_analysis,
        x="abandonment_bucket",
        y="cart_count",
        title="Abandoned Carts by Time Since Abandonment"
    )

    st.plotly_chart(fig2, use_container_width=True)

    st.subheader("Category Analysis")
    st.dataframe(category_analysis, use_container_width=True)

st.sidebar.divider()
st.sidebar.caption("ShopPilot AI | Powered by Gemini")
st.sidebar.caption("UrbanCart Demo Store")
