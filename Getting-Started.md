# Quick Start with Docker Compose
To use Deep-ThreatModel, you’ll need API keys for OpenAI and Google Custom Search Engine (CSE). Below are instructions on how to obtain them, followed by steps to set up the project using Docker Compose.

### Retrieving API Keys
1. OpenAI API Key:
   - Sign up for an account at OpenAI.
   - Once logged in, navigate to the API section and generate a new API key.
   - Copy this key for use in the .env file.
2. Google API Key and CSE ID:
   - Go to the Google Cloud Console.
   - Create a new project (or use an existing one).
   - Enable the Custom Search API in the API Library.
   - Generate an API key under Credentials > Create Credentials > API Key.
   - Set up a Custom Search Engine (CSE) at Google CSE and obtain your CSE ID.
   - Copy both the API key and CSE ID for use in the .env file.

### Setup the container
1. Clone or Download the Project 
2. Create your `.env`
    ```bash
        OPENAI_API_KEY=your_actual_openai_api_key
        GOOGLE_API_KEY=your_actual_google_api_key
        GOOGLE_CSE_ID=your_actual_google_cse_id
    ```
3. Build and Start the Containers `docker compose up -d`
4. Access at `http://localhost:5173`

# Run the Threat Modeling
Starting the threat modeling process is simple and straightforward. Follow these steps to ensure a smooth experience:

1. Prepare Your Design Document
Before you begin, make sure your design document is ready with the following:
   - Flow Diagrams: These must be created in Mermaid format (note: image processing is not currently supported).
   - Textual Descriptions: Include detailed explanations, assumptions, and any relevant details about your system’s architecture.
2. Initiate the Modeling
Locate the `Start Modeling` button on the right side of the navigation bar and click it to begin the process.
3. View Results
The modeling results will stream in real-time to the Findings Panel at the bottom of the page.

### Note on Processing Time
The threat modeling process may take some time to complete. This is due to the thorough analysis performed:

- The entire design document is processed and converted into a format optimized for Large Language Model (LLM) analysis.
- For each identified threat, a dedicated research process is triggered to generate tailored mitigation strategies.

To learn more about the processing, go checkout the Core Concept page 