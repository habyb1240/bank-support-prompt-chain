Intelligent Bank Customer Support System

This project simulates an AI-powered customer support system for a bank that intelligently understands, categorizes, and responds to customer queries using a prompt chaining technique.
It demonstrates how AI reasoning can be broken into structured stages to interpret customer intent and generate context-aware responses.

🎯 Project Objectives

Build a 5-step prompt chain that processes free-text customer queries.

Use each prompt to guide the AI through understanding → classification → detail extraction → response generation.

Show how AI can assist in banking customer support automation.


⚙️ Functional Workflow

The system processes a customer message in five reasoning stages:

Step	Function	Description

1️⃣	Interpret Intent	Understand what the customer wants or reports.
2️⃣	Map to Categories	Suggest all possible relevant categories.
3️⃣	Choose Category	Select the single most appropriate category.
4️⃣	Extract Details	Identify key data such as date, amount, card type, etc.
5️⃣	Generate Response	Produce a polite, helpful reply for the customer.


🗂️ Available Categories

Every query is classified into one of the following:

Account Opening

Billing Issue

Account Access

Transaction Inquiry

Card Services

Account Statement

Loan Inquiry

General Information


🧩 Files Overview

Bank_Support_System/
│
├── prompts.py         # Defines all 5 prompt templates for the reasoning chain
├── bank_chatbot.py    # Main executable program
└── README.md          # Project documentation


