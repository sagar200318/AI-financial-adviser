# AI Financial Advisor 🏦

An intelligent financial document analysis and advisory platform built with Streamlit and Google Gemini AI.

## 🌟 Features

- **📊 Financial Document Analysis**: Upload and analyze PDF, Excel, CSV financial documents
- **🤖 AI-Powered Insights**: Get comprehensive financial analysis using Google Gemini AI
- **💬 Interactive Chat**: Ask specific questions about your financial documents
- **📈 Key Metrics Extraction**: Automatically identify important financial ratios and metrics
- **🔍 Risk Assessment**: Evaluate financial risks and get recommendations
- **📋 Multi-Session Management**: Handle multiple financial analysis sessions simultaneously
- **🎨 Modern UI**: Clean, dark-themed interface with responsive design

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- Google Gemini API key (get one from [Google AI Studio](https://makersuite.google.com/app/apikey))

### Installation

1. **Clone or extract the application**
   ```bash
   cd ai_financial_advisor
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   ```bash
   # Copy the environment template
   cp .env.template .env

   # Edit .env and add your Google Gemini API key
   GOOGLE_API_KEY=your_api_key_here
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

5. **Open your browser**
   - Navigate to `http://localhost:8501`
   - Start uploading financial documents and chatting!

## 📁 Project Structure

```
ai_financial_advisor/
├── app.py                          # Main Streamlit application
├── requirements.txt                # Python dependencies
├── .env.template                   # Environment variables template
├── README.md                       # This file
├── assets/
│   └── css/
│       └── style.css              # Custom CSS styling
├── src/
│   ├── modules/
│   │   ├── financial_processor.py # Document processing logic
│   │   ├── gemini_client.py       # Google Gemini AI integration
│   │   └── chat_manager.py        # Chat session management
│   ├── config/
│   │   └── settings.py            # Application configuration
│   └── utils/
│       └── helpers.py             # Utility functions
├── data/                          # Data storage (created at runtime)
└── tests/                         # Test files (for future development)
```

## 📊 Supported File Formats

- **PDF**: Financial statements, reports, annual reports
- **Excel (.xlsx, .xls)**: Financial models, budgets, data analysis
- **CSV**: Financial data, transaction records, metrics
- **Text (.txt)**: Financial narratives, meeting notes

## 🔧 Configuration

### Environment Variables

Edit your `.env` file to customize the application:

```env
# Google Gemini API Configuration
GOOGLE_API_KEY=your_google_gemini_api_key_here
DEFAULT_MODEL=gemini-1.5-flash

# AI Model Settings
MAX_TOKENS=8192
TEMPERATURE=0.3

# Application Settings
MAX_FILE_SIZE_MB=10
MAX_CHAT_HISTORY=50
MAX_SESSIONS=20

# UI Settings
THEME=dark
SIDEBAR_EXPANDED=true
```

### Getting Your Google Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Create a new API key
4. Copy the key to your `.env` file

## 💡 Usage Examples

### Analyzing Financial Statements

1. **Create a new session** from the sidebar
2. **Upload your financial document** (PDF, Excel, or CSV)
3. **Get instant AI analysis** with key insights and metrics
4. **Ask specific questions** like:
   - "What is the debt-to-equity ratio?"
   - "How has revenue grown over the past year?"
   - "What are the main financial risks?"
   - "What recommendations do you have for improving cash flow?"

### Financial Document Types

- **Balance Sheets**: Get liquidity ratios, leverage analysis
- **Income Statements**: Profitability analysis, margin trends  
- **Cash Flow Statements**: Cash management insights
- **Budget Files**: Variance analysis, performance review
- **Financial Models**: Scenario analysis, projections

## 🎨 Features in Detail

### 🤖 AI Analysis Capabilities

- **Comprehensive Financial Health Assessment**
- **Key Ratio Calculations** (Current Ratio, ROE, Debt-to-Equity, etc.)
- **Trend Analysis** and Growth Pattern Recognition
- **Risk Assessment** and Warning Indicators
- **Strategic Recommendations** and Action Items

### 💬 Interactive Chat Features

- **Document-Specific Q&A**: Ask questions about uploaded documents
- **Quick Analysis Buttons**: One-click insights for common queries
- **Multi-Session Support**: Separate conversations for different documents
- **Chat History**: Review past conversations and analysis

### 📊 Smart Document Processing

- **Auto-Detection**: Automatically identifies financial data patterns
- **Multi-Format Support**: Handles various file types seamlessly
- **Data Extraction**: Pulls key financial metrics and numbers
- **Content Summarization**: Provides concise document overviews

## 🛠️ Development

### Running in Development Mode

```bash
# Install development dependencies
pip install -r requirements.txt

# Set debug mode in Streamlit
export STREAMLIT_DEBUG=true

# Run with auto-reload
streamlit run app.py --logger.level=debug
```

### Project Architecture

The application follows a modular architecture:

- **`app.py`**: Main Streamlit application and UI logic
- **`financial_processor.py`**: Document parsing and data extraction
- **`gemini_client.py`**: AI model integration and prompt management
- **`chat_manager.py`**: Session and conversation state management
- **`settings.py`**: Configuration and application settings
- **`helpers.py`**: Utility functions and common operations

## 🚨 Troubleshooting

### Common Issues

1. **"API Key not found" error**
   - Ensure your `.env` file contains `GOOGLE_API_KEY=your_key_here`
   - Restart the application after adding the key

2. **File upload fails**
   - Check file size (default limit: 10MB)
   - Ensure file format is supported
   - Try refreshing the page

3. **Slow AI responses**
   - Large documents may take time to process
   - Consider reducing document size
   - Check your internet connection

4. **Import errors**
   - Run `pip install -r requirements.txt` to ensure all dependencies are installed
   - Check Python version (3.8+ required)

### Getting Help

- Check the [Streamlit Documentation](https://docs.streamlit.io/)
- Review [Google Gemini API Docs](https://ai.google.dev/docs)
- File issues for bugs or feature requests

## 📈 Roadmap

### Upcoming Features

- **📊 Interactive Charts**: Visual financial data representations
- **🏢 Industry Benchmarking**: Compare against industry standards
- **📱 Mobile Optimization**: Enhanced mobile experience
- **🔐 User Authentication**: Multi-user support with secure login
- **📊 Export Reports**: Generate PDF/Excel reports of analysis
- **🔄 Real-time Data**: Connect to financial APIs for live data

### Enhancement Ideas

- **Multi-language Support**: Support for non-English financial documents
- **Template Library**: Pre-built analysis templates for common use cases
- **Integration Options**: Connect with accounting software and financial platforms
- **Advanced Analytics**: Machine learning for predictive financial modeling

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📞 Support

For support, please create an issue in the project repository or contact the development team.

---

**Built with ❤️ using Streamlit and Google Gemini AI**
