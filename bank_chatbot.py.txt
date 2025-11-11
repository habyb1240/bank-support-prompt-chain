# prompt-chain.py
# ---------------------------------------------------
# Intelligent Bank Customer Support System - Prompt Chain
# ---------------------------------------------------
# This script implements a 5-step reasoning chain that processes
# customer banking queries in stages: intent → classification → response.
# It uses OpenAI's API (or any other AI API) to simulate real conversational logic.
# ---------------------------------------------------

from openai import OpenAI
from prompts import (
    INTERPRET_INTENT_PROMPT,
    MAP_TO_CATEGORIES_PROMPT,
    CHOOSE_CATEGORY_PROMPT,
    EXTRACT_DETAILS_PROMPT,
    GENERATE_RESPONSE_PROMPT
)

# Initialize OpenAI client (make sure your API key is set in environment)
client = OpenAI()

def run_prompt_chain(customer_query: str):
    """
    Runs the 5-step prompt chain for the intelligent banking assistant.
    Input:  Customer query (string)
    Output: List of 5 intermediate reasoning steps
    """

    outputs = []  # To store all stages of reasoning

    # --- Step 1: Interpret Customer Intent ---
    step1_input = f"{INTERPRET_INTENT_PROMPT}\nCustomer: {customer_query}"
    step1_response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": step1_input}]
    )
    intent = step1_response.choices[0].message.content.strip()
    outputs.append(intent)

    # --- Step 2: Map Query to Possible Categories ---
    step2_input = f"{MAP_TO_CATEGORIES_PROMPT}\nCustomer: {customer_query}"
    step2_response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": step2_input}]
    )
    possible_categories = step2_response.choices[0].message.content.strip()
    outputs.append(possible_categories)

    # --- Step 3: Choose the Most Appropriate Category ---
    step3_input = f"{CHOOSE_CATEGORY_PROMPT}\nPossible Categories: {possible_categories}"
    step3_response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": step3_input}]
    )
    chosen_category = step3_response.choices[0].message.content.strip()
    outputs.append(chosen_category)

    # --- Step 4: Extract Additional Details ---
    step4_input = f"{EXTRACT_DETAILS_PROMPT}\nCustomer: {customer_query}"
    step4_response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": step4_input}]
    )
    details = step4_response.choices[0].message.content.strip()
    outputs.append(details)

    # --- Step 5: Generate a Short, Polite Response ---
    step5_input = f"{GENERATE_RESPONSE_PROMPT}\nCategory: {chosen_category}\nDetails: {details}"
    step5_response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": step5_input}]
    )
    final_reply = step5_response.choices[0].message.content.strip()
    outputs.append(final_reply)

    return outputs


# ---------------------------------------------------
# Example run (for quick test)
# ---------------------------------------------------
if __name__ == "__main__":
    print("=== Intelligent Bank Support System ===")
    customer_query = input("Enter customer query: ")
    result = run_prompt_chain(customer_query)

    print("\n--- Prompt Chain Outputs ---")
    for i, step in enumerate(result, start=1):
        print(f"Step {i}: {step}")


