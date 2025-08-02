🩺 Medical Report Analyser 🔬
This project is a powerful application built with CrewAI that leverages a team of AI agents to analyze a medical blood report, research relevant health articles, and provide actionable health recommendations. The system automates the process of interpreting complex medical data and translating it into clear, helpful advice, all within a conversational framework.

✨ Features

This project utilizes a CrewAI framework with a specialized team of agents, each with a unique role to complete the analysis:

👨‍⚕️ Blood Test Analyst: This agent is a medical expert focused on interpreting the blood test report. Its main job is to analyze the raw data and produce a summary of the findings.

🔍 Article Researcher: Acting as an expert researcher, this agent takes the findings from the Blood Test Analyst and searches for relevant health articles using integrated search tools.

📝 Health Advisor: This agent, with extensive knowledge in providing health advice, formulates clear and concise health recommendations based on the articles found by the researcher.

The workflow is orchestrated through a series of interconnected tasks:

📋 Analyze Blood Test Task: The Blood Test Analyst analyzes the blood report provided.

📚 Find Articles Task: The Article Researcher uses the analysis summary to find relevant health articles.

✅ Provide Recommendations Task: The Health Advisor generates health recommendations with links to the source articles based on the research findings.

🛠️ Prerequisites

Before running this project, you need to ensure the following libraries are installed and API keys are configured.

Install Required Libraries:
Install crewai, PyPDF2, and crewai_tools:

Bash
!pip install crewai PyPDF2 crewai_tools
API Keys:
You must set your API keys for SERPER and OpenAI as environment variables.

Python
import os
os.environ["SERPER_API_KEY"] = "<Your Serper Key>"
os.environ["OPENAI_API_KEY"] = "<Your openAI key>"
🚀 Usage

Prepare the Input: The project is designed to analyze a medical report. The report content is expected to be provided as a string, such as a PDF's text content. In the notebook, a sample report is used to test the functionality.

Run the Crew: Once the agents and tasks are defined, the crew can be initiated with a single command to execute the full analysis pipeline:

Python
crew.kickoff()
💡 Example Output

After the crew successfully completes its tasks, the final output will be a comprehensive set of health recommendations, often with links to supporting articles. An example output shows the Health Advisor providing a list of key health recommendations and citations for further reading.
