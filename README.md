Domain RAG Crawler is an end-to-end pipeline that automates the process of extracting, structuring, and querying publicly available data from financial or regulatory websites (like FDIC, OCC, or CFPB).

It begins by crawling an entire website domain, capturing both HTML text content and linked PDFs, storing them locally. These documents are then processed, cleaned, and embedded using LangChain and OpenAI embeddings to build a Retrieval-Augmented Generation (RAG) system.

The end result is a searchable, AI-powered knowledge base that can answer complex, context-aware questions about the scraped content — making it a powerful tool for research, compliance monitoring, and data analysis.

<img width="1096" height="613" alt="image" src="https://github.com/user-attachments/assets/cc21cadf-709a-46e3-9952-84973f787a15" />



**Potential Use Cases**

1. Regulatory Document Analysis
Automatically collect and index circulars, disclosures, and compliance publications from sources like FDIC, OCC, or the Federal Reserve.
Build internal AI tools to answer regulatory questions or summarize new policy updates.

2. Credit and Risk Insights
Combine data from regulatory bodies with internal credit data to generate better risk narratives and compliance reports.

3. AI-Powered Knowledge Base
Provide customer service or audit teams with natural language access to complex regulatory material.

4. Competitive or Market Research
Continuously scrape and summarize public product disclosures or rate sheets from other banks.

5. Benchmarking studies via opensource data present on websites like FDIC.





