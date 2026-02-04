# Project Requirements

## Data Pipeline

On the data side, we have to do the following:
- Collect data from LinkedIn, Medium, Substack, and GitHub completely autonomously and on a schedule
- Standardize the crawled data and store it in a data warehouse
- Clean the raw data
- Create instruct datasets for fine-tuning an LLM
- Chunk and embed the cleaned data. Store the vectorized data into a vector DB for RAG.

## Training

For training, we have to do the following:
- Fine-tune LLMs of various sizes (7B, 14B, 30B, or 70B parameters)
- Fine-tune on instruction datasets of multiple sizes
- Switch between LLM types (for example, between Mistral, Llama, and GPT)
- Track and compare experiments
- Test potential production LLM candidates before deploying them
- Automatically start the training when new instruction datasets are available.

## Inference

The inference code will have the following properties:
- A REST API interface for clients to interact with the LLM Twin
- Access to the vector DB in real time for RAG
- Inference with LLMs of various sizes
- Autoscaling based on user requests
- Automatically deploy the LLMs that pass the evaluation step.

## LLMOps

The system will support the following LLMOps features:
- Instruction dataset versioning, lineage, and reusability
- Model versioning, lineage, and reusability
- Experiment tracking
- Continuous training, continuous integration, and continuous delivery (CT/CI/CD)
- Prompt and system monitoring