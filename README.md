# 📚 AI Book Recommendation System

An intelligent book recommendation system that uses semantic search and emotion-based filtering to suggest books based on natural language queries.

## Features

- **Semantic Search**: Find books using natural language descriptions
- **Emotion-Based Filtering**: Filter books by emotional tone (Happy, Sad, Angry, Surprising, Suspenseful)
- **Category Filtering**: Browse by genre (Fiction, Non-fiction, Children's, etc.)
- **Interactive Web Interface**: Clean, user-friendly Gradio-based UI
- **Real-time Recommendations**: Instant results powered by vector search

## Quick Start

### Prerequisites

- Python 3.8+
- OpenAI API key (optional)
- Hugging Face API key

### Installation

```bash
# Install dependencies
pip install -r requirements.txt

# Set up environment variables
# Create .env file with:
# OPENAI_API_KEY=your_openai_key_here
# HUGGINGFACE_API_KEY=your_hf_key_here

# Run the application
python gradio-dashboard.py
```

The application will launch in your browser at `http://localhost:7860`

## How It Works

1. **Enter a description** of what you're looking for (e.g., "thrilling mystery with unexpected twists")
2. **Select filters** for category and emotional tone
3. **Get personalized recommendations** with book covers and details

## Technology Stack

- **Backend**: Python, LangChain
- **Vector Database**: ChromaDB for semantic search
- **ML Models**:
  - Sentence Transformers (all-MiniLM-L6-v2) for embeddings
  - BART for zero-shot classification
  - DistilRoBERTa for emotion analysis
- **Frontend**: Gradio for interactive web interface
- **Data Processing**: Pandas, NumPy, scikit-learn

## Project Structure

- `gradio-dashboard.py` - Main application
- `data-exploration.ipynb` - Data cleaning and analysis
- `sentiment-analysis.ipynb` - Emotion classification
- `vector-search.ipynb` - Vector database setup
- `books_cleaned.csv` - Processed book dataset (5,197 books)

## Dataset

The system uses a curated dataset of 5,000+ books with:

- Rich descriptions and metadata
- Emotion classifications
- Category labels
- Publication details and ratings
