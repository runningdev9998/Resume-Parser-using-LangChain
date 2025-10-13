# 📄 Resume Parser using LangChain

A powerful resume parsing application built with LangChain and Google's Gemini AI that extracts structured information from resumes in various formats (PDF, DOCX, TXT).

## 🚀 Features

- **Multi-format Support**: Parse resumes in PDF, DOCX, and TXT formats
- **AI-Powered Extraction**: Uses Google's Gemini 2.5 Flash model for intelligent text parsing
- **Structured Output**: Extracts information into well-organized JSON format
- **Interactive Web Interface**: Built with Streamlit for easy file uploads and real-time parsing
- **Preview Functionality**: View extracted text before processing

## 📋 Extracted Information

The parser extracts the following fields from resumes:

- **Personal Information**: Name, Email, Phone, LinkedIn
- **Skills**: Technical and soft skills
- **Education**: Academic background and qualifications
- **Experience**: Work history and professional experience
- **Projects**: Personal and professional projects
- **Certifications**: Professional certifications and licenses
- **Languages**: Known languages

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd resume-parser
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   - Create a `.env` file in the root directory
   - Add your Google API key:
     ```
     GOOGLE_API_KEY=your_google_api_key_here
     ```

4. **Get Google API Key**
   - Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Create a new API key for Gemini
   - Copy the key to your `.env` file

## 🚀 Usage

1. **Start the application**
   ```bash
   streamlit run main.py
   ```

2. **Open your browser**
   - Navigate to `http://localhost:8501`

3. **Upload and Parse**
   - Upload your resume file (PDF, DOCX, or TXT)
   - Preview the extracted text
   - Click "Ask Resume" to parse the information
   - View the structured JSON output

## 📁 Project Structure

```
├── .env                 # Environment variables (API keys)
├── .gitignore          # Git ignore rules
├── main.py             # Main application file
├── requirements.txt    # Python dependencies
├── temp_files/         # Temporary file storage
└── README.md          # Project documentation
```

## 🔧 Dependencies

- **LangChain**: Framework for building LLM applications
- **Streamlit**: Web application framework
- **Google Generative AI**: Integration with Google's Gemini model
- **Document Loaders**: For parsing PDF, DOCX, and TXT files
- **python-dotenv**: Environment variable management

## 📖 How It Works

1. **File Upload**: Users upload resume files through the Streamlit interface
2. **Document Loading**: The appropriate loader (PyPDFLoader, Docx2txtLoader, or TextLoader) processes the file
3. **Text Extraction**: Content is extracted and prepared for AI processing
4. **AI Processing**: Google's Gemini model analyzes the text using a structured prompt
5. **JSON Output**: Extracted information is returned as structured JSON data

## 🎯 Output Format

```json
{
  "Name": "John Doe",
  "Email": "john.doe@email.com",
  "Phone": "+1-234-567-8900",
  "LinkedIn": "linkedin.com/in/johndoe",
  "Skills": ["Python", "Machine Learning", "Data Analysis"],
  "Education": ["Bachelor's in Computer Science"],
  "Experience": ["Software Engineer at XYZ Corp"],
  "Projects": ["Resume Parser Application"],
  "Certifications": ["AWS Cloud Practitioner"],
  "Languages": ["English", "Spanish"]
}
```

## 🔒 Privacy & Security

- Uploaded files are temporarily stored and processed locally
- No data is permanently stored on servers
- Temporary files are automatically managed
- API keys are securely stored in environment variables

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- LangChain for the powerful framework
- Google AI for the Gemini model
- Streamlit for the intuitive web interface

