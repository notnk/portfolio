# Navneeth Krishna S Pai

**Java backend engineer · Applied AI · Kochi, India**

I build Java services with Spring Boot and PostgreSQL. In Python, I work on document search, ticket routing and machine learning.

[Portfolio](https://notnk.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/navneethpai/) · [GitHub](https://github.com/notnk)

## Selected projects

### KINU wardrobe API — Java backend

I built a Spring Boot API for a wardrobe app that accepts photos from a phone. People can browse cleaned previews, download originals and edit garment details without uploading the photos again.

The catalogue endpoint returns only metadata. A separate endpoint serves the requested image. I used JDBC to store both versions in PostgreSQL and Flyway to version the schema.

*Java 21 · Spring Boot · JDBC · PostgreSQL · Flyway*

[Java API](https://github.com/notnk/kinu/blob/main/src/main/java/local/Kinu.java) · [Database schema](https://github.com/notnk/kinu/blob/main/src/main/resources/db/migration/V1__closet.sql)

### ServiceNow ticket triage — Hackathon · First place

A ticket sent to the wrong team has to be reassigned before anyone can resolve it. I designed a routing assistant that recommends a category and priority for each new request.

I used Azure embeddings to represent ticket descriptions and FAISS to retrieve similar past cases. Those examples give the assistant context for its recommendation.

*FAISS · Azure embeddings · ServiceNow*

### Document Q&A for banking — Applied AI · Prototype

I built a compliance assistant that answers questions about banking documents and cites the source passages. It also reads scanned pages so users can search documents that lack selectable text.

For retrieval-augmented generation (RAG), I used FastAPI to route questions by complexity and ChromaDB to retrieve relevant passages. The React interface lets users check citations and give feedback on each answer.

*Python · FastAPI · ChromaDB · React*

### Market headlines and price models — Machine learning · Capstone

My final-year project explored two questions. Can news headlines help classify market direction? How closely can a model estimate closing prices from historical market data?

A random forest classifier learns from word counts in earlier headlines and predicts market direction for later dates. A separate random forest regressor estimates closing prices. Its random train-test split measures estimation error but leaves forecasting performance untested.

*Python · pandas · scikit-learn · Tkinter*

[Headline classifier](https://github.com/notnk/Stock-market-predication-using-ML/blob/master/rf.py) · [Price regression](https://github.com/notnk/Stock-market-predication-using-ML/blob/master/train.py)

## Experience and education

Since September 2022, I’ve worked at Tata Consultancy Services on Java services, reporting systems on Google Cloud and support automation. I work with QA and DevOps teams to make releases more reliable.

B.Tech. in Information Technology, Rajagiri School of Engineering and Technology, 2018–2022.
