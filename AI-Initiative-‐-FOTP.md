# Hiring Manager Assistant (Copilot Studio)
```mermaid
graph TD
    A[CPower Policy Chatbot] --> B[Answer Policy Questions]
    A --> C[Job Requisitions]
    A --> D[Job Offers]
    
    C --> C1[Create Requisition]
    C --> C2[Retrieve Requisition]
    C --> C3[List Requisitions]
    
    C1 --> C1A[Generate Job Description]
    
    D --> D1[Submit Job Offer]
    D --> D2[View Job Offers]
    
    B --> B1[Query Company Policies]
    B --> B2[Return Policy Information]
    
    C1A --> C1B[Use Generated Description in Requisition]
    
    style A fill:#2E86AB
    style B fill:#A23B72
    style C fill:#F18F01
    style D fill:#C73E1D
    style C1A fill:#06A77D
```

# Hiring Manger Portal
```mermaid
graph TD
    A[Hiring Manager Portal] --> B[Add Candidate Form]
    B --> C[Enter Candidate Details]
    C --> D[Enter Prompt/Notes]
    D --> E{Save Candidate}
    E --> F[SQL Database]
    F --> G[(Candidates Table)]
    F --> H[(Prompts Table)]
    E --> I[API Call]
```
<img width="289" height="312" alt="image" src="https://github.com/user-attachments/assets/6671ad31-a8a5-4a1e-a7b8-a1c38a326a9e" />

# Multi-Agent Resume Analysis and Scoring

### Orchestration Pattern
Hiring Agent uses the **concurrent** pattern. See: 
[AI Agent Orchestration Patterns - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns)

```mermaid
graph TD
    A[Input] --> HA["Hiring Agent (Orchestrator)"]
        HA --> LA["⚡ Logic App (Resumes)"]
        LA --> HA
        HA --> IA[Interview Agent]
        HA --> EHA[Employee Handbook Agent]
        HA --> WHA[Work History Agent]
        HA --> BA[Benefits Agent]
        HA --> SA[Sentiments Agent]

        IA --> EMAIL["📨 Send Interview Questions via Email"]
        EHA --> SEARCH["🔍 Azure AI Search (Vector Index)"]
        
        BA --> AF["⚡ Azure Function"]
        SA --> AF
        
        IA --> HA
        EHA --> HA
        WHA --> HA
        BA --> HA
        SA --> HA

        HA --> DEC["Aggregate results to output hiring decision and score"]
        DEC --> END[Output]

        subgraph Concurrent Tasks
            IA
            EHA
            WHA
            BA
            SA
        end
    style HA fill:#5B9BD5,stroke:#7CB5EC,stroke-width:3px,color:#fff
    style DEC fill:#FFA500,stroke:#FFD700,stroke-width:3px,color:#000
    style EMAIL fill:#2ECC71,stroke:#27AE60,stroke-width:2px,color:#fff
    style AF fill:#0078D4,stroke:#00BCF2,stroke-width:2px,color:#fff
    style SEARCH fill:#0078D4,stroke:#00BCF2,stroke-width:2px,color:#fff
    style LA fill:#0078D4,stroke:#00BCF2,stroke-width:2px,color:#fff
    
    style IA fill:#34495E,stroke:#5DADE2,stroke-width:2px,color:#ECF0F1
    style EHA fill:#34495E,stroke:#5DADE2,stroke-width:2px,color:#ECF0F1
    style WHA fill:#34495E,stroke:#5DADE2,stroke-width:2px,color:#ECF0F1
    style BA fill:#34495E,stroke:#5DADE2,stroke-width:2px,color:#ECF0F1
    style SA fill:#34495E,stroke:#5DADE2,stroke-width:2px,color:#ECF0F1

linkStyle 10,11,12,13,14 stroke:#2ECC71,stroke-width:2px
```

### Azure Function Proxy
This is a workaround to bridge Copilot Studio assistant with AI Foundry agent.

```mermaid
graph LR
    A[Client] -->|HTTP Request| B[Azure Function]
    B -->|Send Message| C[Using MAF SDK]
    C -->|Route Request| D[AI Foundry Hiring Agent]
    D -->|Process & Respond| C
    C -->|Return Response| B
    B -->|HTTP Response| A
```
### Microsoft Agent Framework SDK
Proxy function uses Microsoft Agent Framework, the successor to Semantic Kernel and AutoGen, to call AI Foundry Hiring Agent. The graph below is Semantic Kernel, but can also be accomplished using MAF.
<img width="810" height="451" alt="image" src="https://github.com/user-attachments/assets/648100af-0712-4a4d-9fdd-59e5eef06b18" />

[Repo: ai-team-fotp-func](https://github.com/edmondcpower/ai-team-fotp-func)

#### Request
* If no threadId is provided, the function will create a new one and return to the client to be reused for subsequent requests.

```json
POST /api/message
Header:
x-functions-key: [Key]
Content-Type: application/json
{
	"message": "blah blah, prompt",
	"threadId": "[guid]",
	"resumeId": "[resumeId]"
}
```
#### Response
```json
{
	"message": "blah blah, answer",
	"threadId": "[guid]"
}
```

# Demo

## Example 1
### Prompt
Given resume Id abc123. Give me a brief analysis of this candidate's resume whether CPower should hire them or not for the position of a Video Editor for the next 10 years. Candidate prefers to wear shorts.

### Response
<img width="893" height="536" alt="image" src="https://github.com/user-attachments/assets/e57ec4c3-b24d-4941-8562-3d29b9ef15ba" />
<img width="877" height="438" alt="image" src="https://github.com/user-attachments/assets/8a072d95-0026-49a1-8305-a2f7ed63b3be" />

## Example 2
### Prompt
She said if work life balance at CPower is not better than her current employer, she would not accept the offer.

### Response
```
### Reassessment Based on Work-Life Balance Comparison  

Kristen Connelly has expressed that she would not accept an offer unless CPower's work-life balance is better than her current employer, Blue Penguin Designs. Based on the sentiment analysis and company policies:  

- **Blue Penguin Designs**: Offers a higher work-life balance rating (4.3, 80% positive) compared to CPower (3.9, 70% positive). Additionally, Blue Penguin Designs provides benefits like flexible PTO and a remote work stipend, which strongly support work-life balance.  

- **CPower**: Offers flexible work arrangements, including remote work eligibility tied to the Family and Medical Leave Act (FMLA). While CPower emphasizes mental health support and reasonable work hours, its work-life balance rating is slightly lower than Blue Penguin Designs.  

### Revised Hireability Scale  
**Hireability Scale**: 6/10  

Kristen's priority for work-life balance may not be fully met at CPower compared to her current employer. While CPower offers competitive benefits, it may not surpass the flexibility and work-life balance provided by Blue Penguin Designs.  

### Final Decision  
Kristen Connelly is a skilled candidate, but her strong preference for superior work-life balance may make her hesitant to join CPower unless the company can offer additional flexibility or benefits to match or exceed her current employer's offerings.  

### Next Steps  
Since the hireability scale is now 6/10, Kristen's candidacy will not be forwarded for further interview consideration unless CPower can address her concerns regarding work-life balance.
```

## Thread Log
<img width="1448" height="756" alt="image" src="https://github.com/user-attachments/assets/dc5cd7f6-2f3e-43eb-b06a-6f441678b62f" />

# Lessons Learned
* Use better LLM specific to resume analysis
* Reduce size of prompt by passing only related information to reduce token consumption
* Use TOON or CSV for efficiency. Toon format: https://toonformat.dev/
* Reduce Temperature so Agents don't get too "creative" in their response
* Leverage new Foundry Agent memory to remember top 3 candidates for comparison