# Load Data from Drive to Pinecone - n8n Workflow

This n8n automation workflow monitors Google Drive for new files and automatically processes them by converting documents to vector embeddings stored in Pinecone for RAG (Retrieval-Augmented Generation) applications.

## Overview

The workflow implements an automated pipeline that:
- Monitors a specific Google Drive folder for new file uploads
- Downloads the newly created files
- Processes document content into vector embeddings
- Stores embeddings in Pinecone vector database

## Components

### Nodes

1. **Google Drive Trigger**
   - Monitors specified folder (`Tesla Earnings`) for new file creation events
   - Polls every minute to detect changes
   - Triggers workflow when new files are detected

2. **Download file**
   - Downloads the file that triggered the workflow
   - Uses the file ID from the trigger event
   - Retrieves content from Google Drive

3. **Pinecone Vector Store**
   - Stores processed document embeddings in Pinecone index (`n8n-rag`)
   - Uses custom namespace (`teslan8n`) for organization
   - Processes embeddings in batches of 900 items

4. **Embeddings OpenAI**
   - Generates vector embeddings using OpenAI's embedding models
   - Provides embeddings to Pinecone Vector Store node

5. **Default Data Loader**
   - Loads binary data (PDF files)
   - Uses PDF loader to extract text content
   - Connects to document processing pipeline

6. **Recursive Character Text Splitter**
   - Splits large documents into smaller chunks
   - Chunk size: 900 characters with 50-character overlap
   - Ensures optimal vector storage and retrieval

## Connection Flow

```
Google Drive Trigger → Download file → Pinecone Vector Store
                              ↓
                      Recursive Character Text Splitter → Default Data Loader → Pinecone Vector Store
                              ↑
                    Embeddings OpenAI → Pinecone Vector Store
```

## Configuration Requirements

### Credentials Needed
- **Google Drive OAuth2**: Access to monitor and download files
- **Pinecone API**: Access to vector database
- **OpenAI API**: For generating embeddings

### Folder Setup
- The monitored folder ID is set to space id
- Only responds to `fileCreated` events


## Features

- **Automated Trigger**: Responds to real-time file creation events
- **Batch Processing**: Handles multiple documents efficiently
- **Configurable Chunking**: Adjustable text splitting parameters
- **Error Handling**: Built-in retry mechanisms through n8n infrastructure
- **Scalable Storage**: Pinecone vector database for high-performance similarity search

## Notes

- This workflow is tagged as part of the "RAG" collection in n8n
- Execution order follows v1 settings
- Binary mode is set to separate handling for document processing
- The workflow is currently active and running