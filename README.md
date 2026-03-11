# Real Estate Document Extraction with Gemini AI - README

## Overview
This Python script extracts structured information from real estate documents using Google's Gemini AI model. It processes Excel files containing property descriptions in Marathi/English and extracts key fields including project names, block numbers, and various area measurements.

## Features

### 1. **Multi-format Area Extraction**
Extracts various area types using regex patterns:
- **Built-up Area** (बिल्टअप / Built-up)
- **Carpet Area** (कार्पेट / Carpet)
- **Saleable Area** (सेलेबल / Saleable)
- **Terrace Area** (टेरेस / Terrace)
- **Balcony Area** (बाल्कनी / Balcony)
- **Other Area** (एरिया / Area)

### 2. **LLM-Aided Extraction**
- Uses Google's Gemini AI for intelligent text parsing
- Translates Marathi project names to English
- Extracts block numbers with context awareness
- Falls back to regex patterns for deterministic extraction

### 3. **Parallel Processing**
- Multi-threaded processing for efficiency
- Configurable worker count
- Progress bar visualization with tqdm

### 4. **Resume Capability**
- Processes data in chunks (configurable size)
- Automatically resumes from last completed chunk
- Temporary file handling with atomic operations
- Prevents duplicate processing

### 5. **Error Handling & Retry Logic**
- Automatic retry on rate limits
- Exponential backoff with jitter
- Graceful handling of API failures

## Input Requirements

### Source File
- Excel file (.xlsx) containing property data
- Expected column: **"Bhumapan"** (contains property descriptions)
- Sheet name configurable (default: "Sheet1")

## Output

### Chunk Files
Individual chunk files saved to specified output directory:
- `extracted_chunk_1.xlsx`, `extracted_chunk_2.xlsx`, etc.
- Temporary files: `extracted_chunk_*.tmp.xlsx`

### Final Merged File
Single Excel file containing all processed data with additional columns:
- `project_name_en` - Project names translated to English
- `Block No` - Block/plot numbers
- `Carpet_Area` - Carpet area with unit
- `BuildUp_Area` - Built-up area with unit
- `Saleable_Area` - Saleable area with unit
- `Terrace_Area` - Terrace area with unit
- `Balcony_Area` - Balcony area with unit
- `Other_Area` - Other area measurements with unit

## Area Extraction Patterns

### Supported Units (Marathi & English)
- Square Meters: चौ.मी, चौमी, चौरस मीटर, वर्ग मीटर, sq.m, sqm, square meter
- Square Feet: चौ.फु, चौफुट, चौरस फुट, वर्ग फुट, sq.ft, sqft, square feet

### Pattern Matching Strategy
1. **Keyword-first**: "बिल्टअप 58.96 चौ.मी"
2. **Value-first**: "58.96 चौ.मी बिल्टअप एरिया"
3. Allows up to 20 characters between keyword and value

## Configuration

### API Key Setup
```python
genai.configure(api_key="YOUR_GEMINI_API_KEY")
```
**Security Note**: Use environment variables instead of hardcoding:
```python
genai.configure(api_key=os.getenv("GOOGLE_API_KEY"))
```

### Model Selection
Current model: `gemma-3-27b-it` (configurable)
Alternative: `gemini-1.5-flash`

## Usage

### Basic Execution
```python
# Set file paths
INPUT_EXCEL_PATH = r"path\to\your\input.xlsx"
FINAL_OUTPUT_PATH = r"path\to\your\output.xlsx"

# Run extraction
if __name__ == "__main__":
    # Convert Excel to CSV
    df_src = pd.read_excel(INPUT_EXCEL_PATH, sheet_name="Sheet1")
    df_src.to_csv("temp_data.csv", index=False)
    
    # Process with resume capability
    run_parallel_extraction(
        input_csv_path="temp_data.csv",
        output_dir="extracted_chunks",
        chunk_size=50,
        max_workers=1,
        resume=True  # Set False to restart
    )
    
    # Merge results
    merge_all_chunks("extracted_chunks", FINAL_OUTPUT_PATH)
```

### Parameters
| Parameter | Description | Default |
|-----------|-------------|---------|
| `chunk_size` | Rows per chunk | 50 |
| `max_workers` | Parallel threads | 1 |
| `resume` | Continue from last chunk | True |

## Resume/Restart Behavior

### Resume Mode (`resume=True`)
- Checks existing chunk files
- Starts from highest completed chunk + 1
- Skips already processed chunks
- Safe for interrupted runs

### Fresh Start (`resume=False`)
- Clears output directory
- Deletes all existing chunk files
- Starts from chunk 1
- Use for reprocessing with changes

## Error Handling

### Rate Limiting
- Detects "quota" or "rate limit" errors
- Implements exponential backoff
- Adds random jitter to prevent thundering herd
- Configurable retry attempts (default: 3)

### API Failures
- Catches and logs exceptions
- Returns None for failed extractions
- Continues processing remaining rows

## Dependencies

### Required Packages
```
pandas
openpyxl
tqdm
google-generativeai
```

Install with:
```bash
pip install pandas openpyxl tqdm google-generativeai
```

## File Structure
```
project/
├── script.py
├── temp_bhumapan_data.csv      # Temporary CSV (auto-generated)
├── extracted_chunks/           # Chunk output directory
│   ├── extracted_chunk_1.xlsx
│   ├── extracted_chunk_2.xlsx
│   └── extracted_chunk_3.tmp.xlsx  # Temporary during processing
└── final_output.xlsx           # Merged result
```

## Limitations & Considerations

1. **API Rate Limits**: Free tier has quota limitations
2. **Language Support**: Optimized for Marathi/English mix
3. **Pattern Complexity**: Some complex area descriptions may require pattern updates
4. **Memory Usage**: Large files should use appropriate chunk sizes
