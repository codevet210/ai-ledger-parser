# 📊 Ledger Parser - Bank Statement & Transaction Analyzer

A powerful Python application that uses OCR (Optical Character Recognition) to extract, parse, and reconcile bank statements and transaction data from PDFs and images. Built with Streamlit for an intuitive web interface, it enables users to edit extracted data, calculate balances, and reconcile multiple ledgers.

## ✨ Features

### 🔍 **OCR & Data Extraction**
- **PDF Processing**: Extract text and tables from bank statement PDFs
- **Image Processing**: Parse transaction data from screenshots and scanned documents
- **Excel Parsing**: Handle existing Excel files with transaction data
- **AI-Powered**: Uses OpenAI and DocTR for intelligent text recognition and data extraction

### 📝 **Data Management & Editing**
- **Interactive Editor**: Edit extracted transaction data directly in the web interface
- **Balance Calculation**: Automatic calculation of running balances based on debits and credits
- **Data Validation**: Built-in validation and error correction for financial data
- **Metadata Extraction**: Capture opening/closing balances, account details, and statement information

### 🔄 **Reconciliation Tools**
- **Dual Ledger Reconciliation**: Compare and reconcile two different financial statements
- **Smart Matching**: Intelligent transaction matching using configurable rules
- **Discrepancy Detection**: Identify and highlight differences between statements
- **Export Options**: Generate reconciled reports in Excel format

### 🎯 **User Experience**
- **Streamlit Web App**: Modern, responsive web interface
- **Real-time Processing**: Instant feedback and live data updates
- **Session Management**: Persistent data across browser sessions
- **File Management**: Support for multiple file formats and batch processing

## 🛠️ Technology Stack

- **Backend**: Python 3.8+
- **OCR Engine**: DocTR (Document Text Recognition)
- **AI Services**: OpenAI API for enhanced text processing
- **Data Processing**: Pandas, NumPy for financial calculations
- **Web Framework**: Streamlit for interactive web interface
- **File Handling**: OpenPyXL, PyPDFium2 for document processing
- **Computer Vision**: OpenCV for image preprocessing

## 📋 Prerequisites

- Python 3.8 or higher
- OpenAI API key (for enhanced text processing)
- Sufficient RAM for OCR processing (recommended: 4GB+)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ledger_parser
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Set up environment variables**
   Create a `.env` file in the project root:
   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. **Run the application**
   ```bash
   streamlit run app.py
   ```

## 📖 Usage Guide

### 1. **Ledger Extraction**
- Navigate to the "Bank Statement Editor" page
- Upload your PDF, image, or Excel file
- The system will automatically extract transaction data
- Edit and validate the extracted information
- Save your processed data

### 2. **Data Editing**
- Modify transaction descriptions, amounts, and dates
- Add or remove transactions as needed
- Set opening balance for accurate calculations
- View real-time balance updates

### 3. **Ledger Reconciliation**
- Go to the "Dual Ledger Reconciliation" page
- Upload two different financial statements
- Configure matching rules and parameters
- Review and download the reconciled report

### 4. **Export & Reports**
- Download processed data in Excel format
- Generate reconciliation reports
- Access metadata and summary information

## 📁 Project Structure

```
ledger_parser/
├── api/                          # Core API modules
│   ├── ocr/                     # OCR and parsing functionality
│   │   ├── excel_parser.py      # Excel file processing
│   │   ├── image_parser.py      # Image/PDF OCR processing
│   │   └── utils/               # Export and validation utilities
│   └── reconciler/              # Reconciliation engine
│       ├── main_processor.py    # Main reconciliation logic
│       ├── matchers.py          # Transaction matching algorithms
│       └── config_utils.py      # Configuration management
├── pages/                       # Streamlit page modules
│   ├── Ledger_Extracter.py     # Main extraction interface
│   ├── Reconcile_Ledgers.py    # Reconciliation interface
│   └── setting.py              # Application settings
├── data/                        # Data storage and output
│   └── output/                 # Generated reports and files
├── app.py                      # Main Streamlit application
├── config.json                 # Application configuration
└── requirements.txt            # Python dependencies
```

## ⚙️ Configuration

The application can be configured through `config.json`:

```json
{
  "ocr_settings": {
    "confidence_threshold": 0.8,
    "max_text_length": 1000
  },
  "reconciliation": {
    "matching_threshold": 0.9,
    "date_tolerance_days": 3
  }
}
```

## 🔧 Customization

### Adding New File Formats
1. Create a new parser in `api/ocr/`
2. Implement the required interface methods
3. Update the main processing logic in the relevant page

### Custom Matching Rules
1. Modify `api/reconciler/matchers.py`
2. Add new matching algorithms
3. Update configuration options

## 📊 Supported File Formats

- **Input**: PDF, PNG, JPG, JPEG, WebP, XLSX, XLS
- **Output**: XLSX (Excel) with formatted data and metadata

## 🚨 Troubleshooting

### Common Issues

1. **OCR Accuracy**: Ensure images are clear and well-lit
2. **Memory Issues**: Close other applications to free up RAM
3. **API Errors**: Verify your OpenAI API key and quota
4. **File Upload**: Check file size limits and format compatibility

### Performance Tips

- Use high-quality images for better OCR results
- Process large files during off-peak hours
- Clear browser cache if experiencing slowdowns

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

- **Documentation**: Check this README and code comments
- **Issues**: Report bugs and feature requests via GitHub Issues
- **Community**: Join discussions in the project's community forum

## 🔮 Roadmap

- [ ] Multi-language OCR support
- [ ] Advanced reconciliation algorithms
- [ ] Cloud storage integration
- [ ] Mobile app version
- [ ] API endpoints for external integrations
- [ ] Machine learning for improved accuracy

---

**Built with ❤️ using Python, Streamlit, and modern AI technologies**
