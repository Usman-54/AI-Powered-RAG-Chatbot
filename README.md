AI-Powered RAG Chatbot
An AI chatbot built with Python and Streamlit. It uses Retrieval-Augmented Generation (RAG) to search a knowledge base and return relevant answers.
Features
- Chat interface built with Streamlit
- Searches a custom AI and machine-learning knowledge base
- Uses sentence-transformers to create text embeddings
- Uses FAISS for similarity search
- Includes simple rule-based replies for common questions
Technologies Used
- Python
- Streamlit
- Sentence Transformers
- FAISS
- NumPy
Run the Project Locally
1. Clone the repository:
   git clone https://github.com/Usman-54/AI-Powered-RAG-Chatbot.git
   cd AI-Powered-RAG-Chatbot
2. Install the dependencies:
   pip install -r requirements.txt
3. Start the app:
   python -m streamlit run app.py
4. Open this address in your browser:
   http://localhost:8501
Project Structure
AI-Powered-RAG-Chatbot/
├── app.py
├── rag_chatbot.py
├── build_knowledge_base.py
├── requirements.txt
├── README.md
└── data/
    └── knowledge_base.txt
Author
Usman

GitHub: @Usman-54
License
This project is available under the MIT License.
