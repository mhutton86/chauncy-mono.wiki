# Email Summarizer Overview
The Email Summarizer aims to read emails from a Gmail account and utilize AI to summarize my emails. In time, I'd like to expand on the summarizer with additional capabilities, such as showing upcoming events, important emails awaiting a response, etc.

# Vision

## Example Input Inbox
![personal gmail inbox list example](https://github.com/user-attachments/assets/c797f930-8e65-40cc-a621-0d613918b3b8)


## Example Summation
### 🔥 Needs Attention
- **All County** – 🛠️ *Electricity out in ½ the living room at xxx Fake Street.*

---

### 💤 Low Priority / FYI
*No action needed, just letting you know what came in:*

- **Hulu** – New device sign-in detected.  
- **Tenant Turner** – Owner report for xxx Fake Street available.  
- **HealthEquity** – Monthly HSA statement is ready.  
- **BiggerPockets** – A new keyword alert was triggered.  
- **Mike Cohn** – Training bundle offer: Fix Broken Retros.  
- **Brian Milner** – Reminder about retrospective coaching session.  
- **Curaleaf AZ / Oishi Sushi** – Local offers & spring promos.  
- **Mermaid Chart** – Welcome to Mermaid Makers community.  
- **Free Items in Olive** – 6 new free neighborhood listings.

# Architecture

```mermaid
flowchart TD
    CM["ChauncyMono - Spring Boot Application"]

    subgraph Modules [Modules within ChauncyMono]
      GS["GmailService"]
      AQS["AiQueryService"]
      DS["DataSummarizer"]
    end

    CM --> GS
    CM --> AQS
    CM --> DS

    GmailAPI["Gmail API"]:::external

    %% Use dashed arrows to represent internet boundary crossing
    GS -. "Fetch emails" .-> GmailAPI
    GmailAPI -. "Return emails" .-> GS

    %% DataSummarizer invokes the other two services and returns data back to ChauncyMono
    DS -- "Call GmailService" --> GS
    DS -- "Call AiQueryService" --> AQS
    DS -- "Return summarized data" --> CM

    classDef external fill:#f9f,stroke:#333,stroke-width:2px,stroke-dasharray: 5,5;

```

Test 1
```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

Another Test


```mermaid
flowchart TD
    A[User Trigger / Scheduled Job] --> B[Spring Boot Application]
    B --> C[Email Integration Module]
    C --> D["Call Gmail API/SDK\ne.g. via REST or client library"]
    D --> E[Receive Personal Emails]
    E --> F[Process & Format Email Content]
    F --> G[AiQueryService]
    G --> H[Query OpenAI Java SDK]
    H --> I[Receive AI Response]
    I --> J[Return Processed Results]

```

# References
