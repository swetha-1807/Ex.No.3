# Ex.No.3-Scenario-Based Report Development Utilizing Diverse Prompting Techniques for the the following Prompt Engineering types with examples - Straightforward Prompts - Tabular Format Prompting - Missing Word Prompting - Preceding Question Prompting.

### **NAME:** SWETHA K

### **REGISTER NUMBER:** 212224230284

### **DATE:** 06/12/2026

## **Aim**

To design and test advanced prompt engineering techniques such as Straightforward Prompting, Tabular Format Prompting, Preceding Question Prompting, and Missing Word Prompting for an AI-powered customer support chatbot. The chatbot is designed to assist customers with product issues, order cancellations, refund requests, and delivery-related queries.

## **Scenario**

An online shopping platform named **QuickCart** plans to introduce an AI chatbot to improve customer service. The chatbot should be capable of:

- Helping customers solve common electronic product issues.
- Providing information about order cancellation and refunds.
- Explaining shipping and delivery options.
- Handling customer complaints politely.
- Providing clear, accurate, and helpful responses.

---

## **Prompt Types Explained**

| **Prompt Type** | **Description** | **Application** | **Example** |
|---|---|---|---|
| **Straightforward Prompt** | Gives a simple instruction to generate a direct response. | Quick customer queries and FAQs. | "Explain how to cancel an online order in three steps." |
| **Tabular Format Prompt** | Requests information in an organized table. | Comparing services and troubleshooting problems. | "Compare different payment methods based on processing time and convenience." |
| **Preceding Question Prompt** | Starts with a question that guides the model to explain a situation before providing a solution. | Complaints and customer assistance. | "Why might an online payment fail? Explain how the customer can resolve it." |
| **Missing Word Prompt** | Provides an incomplete sentence that the model must complete. | Refund policies and standard chatbot messages. | "A refund will be processed within ____ business days." |

---

## **Prompts and Generated Output**

The following prompts were designed and tested using **Claude AI** to observe how different prompt structures influence chatbot responses.

### **1. Straightforward Prompting**

**Prompt 1.1**

```text
Explain how a customer can cancel an online order before it is shipped.
Give the instructions in three simple steps using a polite tone.
```

**Generated Output:**

1. Open the QuickCart application and visit the "My Orders" section.
2. Select the order you want to cancel and click the "Cancel Order" option.
3. Choose a cancellation reason and confirm your request. You will receive a confirmation message once it is completed.

**Prompt 1.2**

```text
A customer says their wireless mouse is not responding.
Suggest four simple troubleshooting steps.
```

**Generated Output:**

1. Check whether the mouse is switched on.
2. Replace or recharge its battery.
3. Reconnect the USB receiver or Bluetooth connection.
4. Restart the computer and test the mouse again.

### **2. Tabular Format Prompting**

**Prompt 2.1**

```text
Prepare a table comparing UPI, debit card and credit card payments
based on processing time, convenience and payment confirmation.
Use simple language suitable for online shoppers.
```

**Generated Output:**

| **Payment Method** | **Processing Time** | **Convenience** | **Confirmation** |
|---|---|---|---|
| UPI | Usually instant | Easy mobile payment | Instant notification |
| Debit Card | Usually instant | Requires card details | Bank confirmation |
| Credit Card | Usually instant | Supports online transactions | Transaction alert |

**Prompt 2.2**

```text
Create a table showing three common smartphone problems,
their possible reasons and a simple solution customers can try.
```

**Generated Output:**

| **Problem** | **Possible Reason** | **Suggested Solution** |
|---|---|---|
| Phone overheating | Heavy applications running in the background | Close unused applications and allow the phone to cool |
| Battery draining quickly | High screen brightness or background activity | Reduce brightness and restrict background applications |
| Apps crashing | Outdated application or insufficient storage | Update the application and clear unnecessary files |

### **3. Preceding Question Prompting**

**Prompt 3.1**

```text
Why can an online refund take longer than expected?
Explain the possible reasons and guide the customer on how
to check the refund status in a reassuring and professional tone.
```

**Generated Output:**

Refunds may take additional time because of bank processing, payment gateway verification, or delays from the original payment provider. We understand that waiting for your money can be frustrating. You can visit the "My Orders" section, select the refunded order, and check its current status. If the refund is still pending beyond the estimated period, please contact our support team with your Order ID.

**Prompt 3.2**

```text
Why might a customer receive a damaged product?
Explain the possible causes and suggest the steps to request
a replacement from the shopping platform.
```

**Generated Output:**

A product may become damaged during transportation, packaging, or handling before it reaches the customer. We apologize for the inconvenience caused. Please open the QuickCart application, go to "My Orders", select the affected product, and choose the "Return or Replace" option. Upload clear photographs of the damaged item and submit the request. Our support team will review it and provide further assistance.

### **4. Missing Word Prompting**

**Prompt 4.1**

```text
Complete the following customer policy statement:
"Customers can request a refund within ____ days of receiving
the product, provided the item meets the ____ conditions."
```

**Generated Output:**

Customers can request a refund within **10 days** of receiving the product, provided the item meets the **return eligibility** conditions.

**Prompt 4.2**

```text
Fill in the missing details in this chatbot response:
"Your complaint reference number is ____.
Our customer support team will respond within ____ working hours
through your registered ____."
```

**Generated Output:**

Your complaint reference number is **QC-5821**. Our customer support team will respond within **24 working hours** through your registered **email address**.

---

## **Comparison of AI Tools**

The following table provides a qualitative comparison of Claude, ChatGPT, and Gemini based on their general response characteristics. These are illustrative observations, not results from a controlled execution of all prompts on the three tools.

| **Prompt Type** | **Claude** | **ChatGPT** | **Gemini** |
|---|---|---|---|
| Straightforward | Provides direct and easy-to-understand instructions. | Produces clear and conversational answers. | Gives simple answers with occasional additional suggestions. |
| Tabular Format | Organizes information into readable tables. | Follows requested table structures clearly. | Provides structured information and useful details. |
| Preceding Question | Explains the situation with a natural and polite tone. | Gives detailed explanations with practical solutions. | Provides organized explanations and suggestions. |
| Missing Word | Completes templates with suitable words and phrases. | Fills missing information and maintains sentence structure. | Generates complete sentences with contextual details. |

---

## **Evaluation**

### **Method: Rubric-Based Scoring**

Each prompting technique is evaluated using five criteria. Scores range from 1 (Poor) to 5 (Excellent).

| **Criterion** | **Description** |
|---|---|
| Accuracy | Checks whether the generated response is relevant and correct. |
| Clarity | Measures how easily customers can understand the answer. |
| Tone | Evaluates politeness and friendliness. |
| Format Adherence | Checks whether the output follows the requested structure. |
| Completeness | Determines whether all required information is provided. |

### **Evaluation of Prompt Types (Claude Outputs)**

| **Prompt Type** | **Accuracy** | **Clarity** | **Tone** | **Format** | **Completeness** | **Total (/25)** |
|---|---:|---:|---:|---:|---:|---:|
| Straightforward | 5 | 5 | 5 | 5 | 4 | 24 |
| Tabular Format | 5 | 5 | 4 | 5 | 5 | 24 |
| Preceding Question | 5 | 5 | 5 | 4 | 5 | 24 |
| Missing Word | 4 | 5 | 4 | 5 | 4 | 22 |

### **Qualitative Evaluation of AI Tools (Estimated Scores)**

| **AI Tool** | **Accuracy** | **Clarity** | **Tone** | **Format** | **Completeness** | **Total (/25)** |
|---|---:|---:|---:|---:|---:|---:|
| Claude | 5 | 5 | 5 | 5 | 4 | 24 |
| ChatGPT | 5 | 5 | 5 | 4 | 5 | 24 |
| Gemini | 4 | 5 | 4 | 4 | 4 | 21 |

**Evaluation Summary**

- **Claude:** Produces natural responses and follows the requested instructions and formatting effectively.
- **ChatGPT:** Provides detailed explanations and practical solutions while maintaining a friendly conversational style.
- **Gemini:** Generates well-organized responses and often includes additional information that may help customers.

These estimated scores represent a general comparison. Actual performance may vary depending on the prompts and AI model versions used.

---

## **Observations**

- **Straightforward Prompting:** Generates quick and simple answers, making it suitable for basic customer questions.
- **Tabular Format Prompting:** Arranges information systematically and makes comparisons easier to understand.
- **Preceding Question Prompting:** Helps the chatbot explain the reasons behind customer problems before suggesting solutions.
- **Missing Word Prompting:** Maintains a consistent response structure and is useful for filling policy statements and support templates.
- Combining different prompting methods can improve the chatbot's response quality and customer experience.

**Note:** The return period, complaint reference number, and response time used in the examples are illustrative values. A real chatbot should retrieve such details from verified company policies and customer records.

---

## **Conclusion**

The experiment demonstrates how different prompt engineering techniques can improve the performance of an AI-powered customer support chatbot. Each technique serves a specific purpose: straightforward prompts provide quick solutions, tabular prompts organize information, preceding question prompts improve explanations, and missing word prompts maintain consistent responses. Using these techniques together helps create a more effective and customer-friendly chatbot.

## **Result**

Thus, four advanced prompt engineering techniques—Straightforward Prompting, Tabular Format Prompting, Preceding Question Prompting, and Missing Word Prompting—were successfully designed, tested, and evaluated for the QuickCart customer support chatbot.


