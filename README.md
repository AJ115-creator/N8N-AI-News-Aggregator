# AI-Powered News Aggregation and Summarization Automation

## Project Overview

This project demonstrates an automated news aggregation and summarization system built using n8n workflow automation platform. The system collects AI-related news articles from multiple sources, processes them through AI summarization, and delivers curated content via Telegram messaging.

## Key Features

- **Multi-Source News Aggregation**: Automatically fetches news articles from GNews API and NewsAPI
- **AI-Powered Summarization**: Utilizes Google Gemini 2.5 Pro model for intelligent content summarization
- **Automated Scheduling**: Runs daily at 10:00 AM IST to provide fresh content
- **Telegram Integration**: Delivers summarized news directly to specified Telegram channels
- **Content Filtering**: Focuses on AI Agents, LLMs, Generative AI, and AWS-related topics
- **Professional Formatting**: Generates clean, readable summaries with article links

## Technical Architecture

The automation workflow consists of the following components:

1. **Scheduled Trigger**: Daily execution at 10:00 AM IST
2. **Data Collection**: Parallel API calls to GNews and NewsAPI
3. **Data Processing**: Article mapping and merging operations
4. **AI Summarization**: Content analysis and summarization using Google Gemini
5. **Content Delivery**: Automated Telegram message distribution

## Workflow Components

- **GNews API Integration**: Fetches articles using search query "AI Agents OR LLMs OR Generative AI OR AWS"
- **NewsAPI Integration**: Retrieves articles with similar search parameters
- **Merge Operations**: Combines data from multiple sources
- **AI Processing**: Google Gemini 2.5 Pro model for intelligent summarization
- **Telegram Bot**: Automated message delivery to specified chat ID

## Installation and Setup

### Prerequisites

- n8n instance (self-hosted or cloud)
- Google Gemini API credentials
- Telegram Bot API token
- GNews API key
- NewsAPI key

### Configuration Steps

1. Import the provided JSON workflow file into your n8n instance
2. Configure the following credentials:
   - Google Gemini API account
   - Telegram Bot API credentials
3. Update API keys in the HTTP request nodes:
   - GNews API key
   - NewsAPI key
4. Set the target Telegram chat ID
5. Activate the workflow

### API Configuration

The workflow requires the following API endpoints and parameters:

**GNews API:**
- Endpoint: `https://gnews.io/api/v4/search`
- Parameters: Query, language (en), API key

**NewsAPI:**
- Endpoint: `https://newsapi.org/v2/everything`
- Parameters: Query, language (en), sortBy (publishedAt), pageSize (20)
- Headers: X-Api-Key

## Usage

Once configured, the automation will:

1. Execute daily at 10:00 AM IST
2. Fetch latest AI-related articles from both news sources
3. Process and merge the collected data
4. Generate intelligent summaries using AI
5. Deliver formatted content via Telegram

## Project Demonstration

For a detailed demonstration of this automation system, please refer to the following video:

[Project Demonstration Video](https://www.youtube.com/watch?v=[VIDEO_ID])

## LinkedIn Post

For additional context and community discussion about this project:

[LinkedIn Post - AI Automation Project](https://www.linkedin.com/posts/aj115_n8n-automation-ai-activity-7363480295687278593-2k-H)

## Technical Specifications

- **Platform**: n8n Workflow Automation
- **AI Model**: Google Gemini 2.5 Pro
- **Scheduling**: Daily at 10:00 AM IST
- **Data Sources**: GNews API, NewsAPI
- **Output**: Telegram messaging
- **Content Focus**: AI Agents, LLMs, Generative AI, AWS

## Customization Options

The workflow can be easily customized for:

- Different news topics and keywords
- Alternative scheduling intervals
- Additional news sources
- Different AI models
- Various output channels (email, Slack, etc.)

## License

This project is provided as-is for educational and demonstration purposes. Please ensure compliance with the terms of service for all integrated APIs and services.

## Contributing

Contributions, suggestions, and improvements are welcome. Please feel free to submit issues or pull requests to enhance the automation workflow.

## Support

For technical support or questions regarding this automation system, please refer to the n8n documentation or create an issue in the project repository.
