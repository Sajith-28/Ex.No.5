# **EXPERIMENT 5**

## **COMPARATIVE ANALYSIS OF DIFFERENT TYPES OF PROMPTING PATTERNS AND EXPLAIN WITH VARIOUS TEST SCENARIOS**

### **1. Aim**

To study and compare different types of prompting patterns used in Generative AI and understand how they produce different outputs by testing them with various test scenarios.

### **2. Introduction**

Prompting is the process of giving instructions or questions to an AI model to generate the required output. A prompt helps the AI understand the user's intention and respond accordingly.

Different prompting patterns are used to improve the accuracy, clarity, and quality of AI-generated responses. By changing the prompt structure, we can observe differences in the output.

### **3. Types of Prompting Patterns**

**1. Zero-Shot Prompting**

Zero-shot prompting means asking the AI to perform a task without providing any examples.

**Example:**
```plaintext
Prompt: Explain Artificial Intelligence in simple words.
```

**Expected Output:**

Artificial Intelligence is a technology that enables machines to perform tasks that normally require human intelligence.

**2. One-Shot Prompting**

One-shot prompting provides one example to help the AI understand the expected format.

**Example:**
```plaintext
Prompt:
Convert the sentence into a question.

Example:
Statement: You are a student.
Question: Are you a student?

Statement: She is a teacher.
```

**Expected Output:**

Is she a teacher?

**3. Few-Shot Prompting**

Few-shot prompting provides multiple examples before asking the AI to perform a task.

**Example:**
```plaintext
Prompt:
Classify the following messages as Positive or Negative.

Example 1:
Message: I love this product.
Sentiment: Positive

Example 2:
Message: The service is very poor.
Sentiment: Negative

Now classify:
Message: The product is excellent.
```

**Expected Output:**

Sentiment: Positive

**4. Chain-of-Thought Prompting**

Chain-of-Thought prompting encourages the AI to solve a problem through intermediate reasoning steps.

**Example:**
```plaintext
Prompt:
A student has 5 books. He buys 3 more
and gives 2 books to his friend.
How many books does he have now?
Explain the calculation step by step.
```

**Expected Output:**

- Initially, the student has 5 books.
- He buys 3 more: 5 + 3 = 8.
- He gives away 2 books: 8 - 2 = 6.

Final Answer: 6 books.

**5. Role-Based Prompting**

Role-based prompting assigns a specific role to the AI to generate responses from that perspective.

**Example:**
```plaintext
Prompt:
Act as a Python programming teacher.
Explain what a loop is to a beginner.
```

**Expected Output:**

A loop is used to execute a set of instructions repeatedly until a condition is satisfied.

**6. Contextual Prompting**

Contextual prompting provides background information to help the AI generate relevant answers.

**Example:**
```plaintext
Prompt:
I am a college student preparing for an interview.
Explain five basic SQL interview questions
with simple answers.
```

**Expected Output:**

The AI provides five beginner-friendly SQL interview questions with answers.

**7. Instruction-Based Prompting**

Instruction-based prompting gives clear and specific instructions to the AI.

**Example:**
```plaintext
Prompt:
Write a paragraph about Machine Learning
in exactly 50 words using simple English.
```

**Expected Output:**

A 50-word paragraph explaining Machine Learning in simple English.

**8. Output Format Prompting**

Output format prompting specifies how the generated answer should be presented.

**Example:**
```plaintext
Prompt:
Explain the advantages of Python in a table
with two columns: Advantage and Explanation.
```

**Expected Output:**

| Advantage | Explanation |
|---|---|
| Easy to learn | Simple syntax |
| Flexible | Supports many applications |
| Libraries | Provides useful built-in and external libraries |

### **4. Test Scenarios**

The following test scenarios are used to compare the performance of different prompting patterns.

| Test Case | Prompting Pattern | Test Scenario | Expected Result |
|---|---|---|---|
| TC01 | Zero-Shot | Explain AI | Basic explanation |
| TC02 | One-Shot | Convert a statement into a question | Follows the given example |
| TC03 | Few-Shot | Classify customer reviews | Correct sentiment classification |
| TC04 | Chain-of-Thought | Solve a mathematical problem | Correct answer with reasoning |
| TC05 | Role-Based | Explain Python as a teacher | Beginner-friendly explanation |
| TC06 | Contextual | Prepare SQL interview questions | Relevant interview questions |
| TC07 | Instruction-Based | Write exactly 50 words | Follows word limit |
| TC08 | Output Format | Generate information in a table | Correct table format |

### **5. Comparative Analysis**

| Prompting Pattern | Examples Required | Main Purpose | Output Quality |
|---|---|---|---|
| Zero-Shot | No | Direct task execution | Depends on prompt clarity |
| One-Shot | One | Understand expected format | Good |
| Few-Shot | Multiple | Learn patterns from examples | Good consistency |
| Chain-of-Thought | No fixed number | Solve complex problems | Better structured reasoning |
| Role-Based | No | Generate role-specific responses | More relevant |
| Contextual | Background information | Provide context-aware answers | More relevant |
| Instruction-Based | No | Follow specific instructions | More controlled |
| Output Format | No | Generate structured output | Better formatting |

### **6. Result**

Different prompting patterns were tested using various scenarios. The experiment showed that prompt structure plays an important role in determining the quality, accuracy, and presentation of AI-generated responses. Few-shot prompting helped maintain consistency, role-based prompting generated relevant responses, and output format prompting produced structured answers.

### **7. Conclusion**

Thus, the comparative analysis of different prompting patterns was successfully performed. Various test scenarios were executed to understand how different prompting techniques influence AI responses. The experiment helped identify the importance of selecting the appropriate prompting pattern based on the task requirements.
