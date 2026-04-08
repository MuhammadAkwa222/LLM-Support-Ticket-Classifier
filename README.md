# LLM-Support-Ticket-Classifier.
An AI-driven ticket classification system that uses Large Language Models (LLMs) to automatically categorize customer support requests. This project demonstrates how to move from Zero-Shot to Few-Shot learning to improve classification accuracy and includes a custom Jammer Alert system for uncertainty detection.

Key Features
Multi-Strategy Classification: Switch between Zero-Shot, Few-Shot, and Fine-Tuned models via the sidebar.

Top-3 Probabilistic Ranking: Instead of just one tag, the system shows the top 3 most likely categories with confidence scores.

Jammer Alert System: A custom logic that flags "flat" probability distributions. If the model is confused (confidence gap < 15%), it triggers an alert for human review.

Interactive Dashboard: Built with Streamlit for real-time testing and data visualization.

Tech Stack
Language: Python 3.x

Framework: Streamlit (Web UI)

Data Handling: Pandas

LLM Simulation: Logic-based probability distribution (can be integrated with OpenAI/HuggingFace).

Visualization: Streamlit native bar charts.

The "Jammer Alert" Logic
The Jammer Alert is designed to prevent "confident wrong answers." It calculates the difference between the highest and lowest probabilities in the Top-3 results.$$Probability Gap = P_{max} - P_{min}$$If the Probability Gap < 0.15, the system assumes the model is guessing between categories and notifies the user that a human agent should double-check the ticket.
