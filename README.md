# Lang-Chain-Framework
**#lang chain framework
# ==========================================================
# Step 1: Install Required Libraries
# ==========================================================
!pip install -q -U langchain langchain-google-genai

# ==========================================================
# Step 2: Import Required Modules
# ==========================================================
import os
from langchain_core.prompts import ChatPromptTemplate
from langchain_google_genai import ChatGoogleGenerativeAI

# ==========================================================
# Step 3: Set Gemini API Key
# Replace with your actual API key
# ==========================================================
os.environ["GOOGLE_API_KEY"] = "YOUR_GEMINI_API_KEY"

# ==========================================================
# Step 4: Initialize Gemini Model
# ==========================================================
llm = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash",
    temperature=0.7
)

# ==========================================================
# Step 5: Create Prompt Template
# ==========================================================
prompt = ChatPromptTemplate.from_messages([
    (
        "system",
        "You are a senior software architect specializing in AI."
    ),
    (
        "human",
        "Explain the concept of {topic} in exactly two sentences."
    )
])

# ==========================================================
# Step 6: Create the LCEL Chain
# ==========================================================
chain = prompt | llm

# ==========================================================
# Step 7: Invoke the Chain
# ==========================================================
response = chain.invoke({"topic": "Natural Language Processing"})

# ==========================================================
# Step 8: Print the Response
# ==========================================================
print(response.content)**
