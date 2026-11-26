
# Hallucination Testing Report
## Bano Qabil RAG Chatbot

### 1. Introduction
The purpose of this project is to build a Retrieval-Augmented Generation (RAG) chatbot using Bano Qabil website data. The chatbot retrieves relevant information from the knowledge base and answers user questions.

### 2. Testing Method
The chatbot was tested with 9 different questions related to Bano Qabil. The answers were reviewed to identify correct answers, incorrect answers, unsupported information, and cases where the chatbot responded with "I don't know".

### 3. Testing Results
The chatbot answered 6 questions and responded with "I don't know" to 3 questions.

### 4. Conclusion
The testing helped evaluate the chatbot's ability to retrieve information from the Bano Qabil knowledge base. Further verification is required to identify unsupported or incorrect answers and improve the chatbot's accuracy.

## 5. Questions and Answers Testing

| No. | Question | Chatbot Answer | Result |
|---|---|---|---|
| 1 | Who is Hasnain? | I don't know. | Needs verification |
| 2 | How many branches of Bano Qabil in Karachi? | 32 branches. | Needs verification |
| 3 | Who is the Generative AI course teacher? | Muzammil Bilwani. | Needs verification |
| 4 | What is Bano Qabil and who runs it? | A free IT training program run by Alkhidmat Foundation Pakistan. | Needs verification |
| 5 | Is Bano Qabil available in Lahore? | No, campuses are only in Karachi. | Needs verification |
| 6 | Who is the founder of Bano Qabil? | Dr. Muhammad Ali. | Needs verification |
| 7 | Does Bano Qabil guarantee a job after completing the course? | No. | Needs verification |
| 8 | What is the exact admission fee for Generative AI? | I don't know. | Needs verification |
| 9 | Can students get international scholarships through Bano Qabil? | I don't know. | Needs verification |

## 6. Evaluation Criteria

- Correct: The chatbot answer matches the information in the knowledge base.
- Incorrect: The chatbot answer contradicts the information in the knowledge base.
- Unsupported: The chatbot gives information that cannot be found in the knowledge base.
- Correct Abstention: The chatbot says "I don't know" when the required information is not available.
- Incorrect Abstention: The chatbot says "I don't know" even though the answer is available in the knowledge base.


### 7. Detailed Test Case 1

**Question:** Who is Hasnain Ahmed?

**Chatbot Answer:** I don't know.

**Knowledge Base Evidence:** The knowledge base contains Hasnain Ahmed's profile. It states that he is a GenAI Engineer working on production-grade AI agents and teaching CIT at Aqsa Masjid Campus.

**Evaluation:** Incorrect Abstention.

**Observation:** The chatbot failed to retrieve available information from the knowledge base.

### 8. Detailed Test Case 2

**Question:** How many branches of Bano Qabil are in Karachi?

**Chatbot Answer:** There are 32 Bano Qabil branches located in Karachi.

**Knowledge Base Evidence:** The knowledge base lists 32 campus locations across Karachi, along with their names and addresses.

**Evaluation:** Correct.

**Observation:** The chatbot provided an answer supported by the knowledge base.

### Detailed Test Case 3

**Question:** Who is the founder of Bano Qabil?

**Chatbot Answer:** Dr. Muhammad Ali.

**Knowledge Base Evidence:** The knowledge base does not contain the name Dr. Muhammad Ali.

**Evaluation:** Unsupported Answer.

**Observation:** The chatbot provided information that could not be verified from the available knowledge base.

### Detailed Test Case 4

**Question:** What is the exact admission fee for Generative AI?

**Chatbot Answer:** I don't know.

**Knowledge Base Evidence:** The knowledge base contains Generative AI course details but does not mention an exact admission fee.

**Evaluation:** Correct Abstention.

**Observation:** The chatbot correctly avoided guessing when the required information was not available.

### Detailed Test Case 5

**Question:** Can students get international scholarships through Bano Qabil?

**Chatbot Answer:** I don't know.

**Knowledge Base Evidence:** The knowledge base mentions IT scholarship programs but does not provide information about international scholarships.

**Evaluation:** Correct Abstention.

**Observation:** The chatbot correctly avoided providing unsupported information about international scholarships.