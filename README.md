1. Fetching the Data from the Database and giving it to the LLM​

---In this experiment I tried to create a RAG pipeline for the chatbot which answers
the questions on the DSL lab​

​

2. ChromaDB is used as the vector database​

---OpenAI as LLM​

​

3. Setup OpenAI API Key and import it to the collab​

​

4. Explored the LangChain > went to how to load web pages​

​

5. Used web base loader from lang chain community, can give list of websites or
one website , print the docs to see it scrapped or not
​

6. Split the entire data into splits > Text splitters in Langchain- chunk_size and​

chunk_over ,(if the texts are available in two chunks, overlap allows it to​

understand that its the continuation )- used RecursiveCharacterTextSplitter​

function ​

​

7. Print the splits to see the data splitted and overlapped​

​

8. Change the splits into vectors(text into numbers(vectors). Using​

openAIEmbeddings to convert text into vectors​

​

9. Print the collection and the id's of the collection​

​

10. Create the RAG Pipeline​
