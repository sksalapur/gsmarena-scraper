# GSMArena Scraper with Database Integration

A comprehensive Python web scraper for GSMArena with SQLite database integration for fast access and professional CLI tooling.

## Features

- 🗄️ **Database Integration**: SQLite database with optimized schema and 15+ indexes
- ⚡ **High Performance**: 11.9x faster queries than JSON-based indexing
- 💾 **Dual Storage**: Saves to both database and JSON files for backup
- 🚀 **Rate Limiting Protection**: Uses ScraperAPI to avoid IP blocks and rate limiting
- 📱 **Top 13 Brands**: Targets the most popular smartphone brands including Nothing
- �️ **Professional CLI**: Comprehensive database management tools
- � **Resume Capability**: Resume scraping from where you left off
- 📊 **Progress Tracking**: Visual progress bars and detailed logging
- � **Advanced Search**: Fast database queries with multiple filters

## Project Structure

```
scrapperapi/
├── gsmarena_scraper.py         # Original scraper class
├── gsmarena_scraper_db.py      # Database-integrated scraper
├── run_scraper.py              # CLI runner with predefined API key
├── db_cli.py                   # Database management CLI
├── db_setup.py                 # Database schema and migration
├── db_query.py                 # Query interface
├── config.py                   # Configuration settings
├── utils.py                    # Utility functions
├── requirements.txt            # Python dependencies
├── README.md                   # This file
├── gsmarena.db                 # SQLite database (created during execution)
└── data/                       # JSON backup directory
    ├── index.json              # Master index file
    ├── resume_state.json       # Resume state (temporary)
    ├── samsung/                # Brand folder
    │   ├── galaxy_s24_ultra.json
    │   └── ...
    ├── apple/
    │   ├── iphone_15_pro_max.json
    │   └── ...
    └── ...
```

## Installation

1. **Clone or download the project files**

2. **Install dependencies**:
   ```powershell
   pip install -r requirements.txt
   ```

3. **Configure API key** (already set in `config.py`):
   - The ScraperAPI key is pre-configured: `8a287981e97fdcbd2e37bf9b1ebef951`

## Usage

### Basic Scraper Commands

**Scrape all top 13 brands**:
```powershell
python run_scraper.py
```

**Scrape a specific brand**:
```powershell
python run_scraper.py --scrape-brand Samsung
python run_scraper.py --scrape-brand Apple
```

**Resume interrupted scraping**:
```powershell
python run_scraper.py --resume
```

**Rebuild index from existing files**:
```powershell
python run_scraper.py --update-index
```

**List available brands**:
```powershell
python run_scraper.py --list-brands
```

**Enable verbose logging**:
```powershell
python run_scraper.py --verbose
```

### Database Management Commands

**View database statistics**:
```powershell
python db_cli.py stats
```

**Search devices**:
```powershell
python db_cli.py search --query "Galaxy S24"
python db_cli.py search --brand Samsung --query "Ultra"
```

**Get device details**:
```powershell
python db_cli.py device --name "Samsung Galaxy S24 Ultra"
```

**View brand information**:
```powershell
python db_cli.py brand --name Samsung
```

**Search by specifications**:
```powershell
python db_cli.py specs --name "RAM" --value "12 GB"
python db_cli.py specs --name "Display"
```

**Compare devices**:
```powershell
python db_cli.py compare --devices "iPhone 15 Pro" "Galaxy S24 Ultra"
```

**Export data**:
```powershell
python db_cli.py export --format json --output devices.json
python db_cli.py export --format csv --output devices.csv --brand Samsung
```

### Advanced Usage

**Using the main scraper directly**:
```powershell
python gsmarena_scraper.py --api-key YOUR_API_KEY --scrape-brand Xiaomi
```

**Custom data directory**:
```powershell
python run_scraper.py --data-dir "custom_data_folder"
```

## Database Status

- **Total Devices**: 2,751 clean records
- **Brands**: 13 major brands  
- **Specifications**: 106,410 detailed specifications
- **Performance**: 11.9x faster than JSON-based queries
- **Storage**: Dual storage (SQLite + JSON backup)

## Configuration

Edit `config.py` to customize:

```python
# ScraperAPI Configuration
SCRAPERAPI_KEY = "your_api_key_here"

# Scraping Configuration
REQUEST_DELAY = 1  # seconds between requests
MAX_RETRIES = 3
BACKOFF_FACTOR = 2

# Data Configuration
DATA_DIR = "data"
```

## Data Structure

### SQLite Database Schema
The scraper uses an optimized SQLite database with the following tables:
- `brands` - Brand information
- `devices` - Device details and metadata  
- `device_specifications` - Detailed specifications (key-value pairs)
- `device_variants` - Device variants and pricing

### JSON Backup Structure

### Index File (`data/index.json`)
```json
{
  "generated_at": "2025-08-07 15:30:45",
  "total_brands": 12,
  "total_devices": 1250,
  "brands": {
    "samsung": {
      "name": "Samsung",
      "devices": ["galaxy_s24_ultra", "galaxy_note_20"],
      "device_count": 89
    }
  },
  "devices": {
    "galaxy_s24_ultra": {
      "name": "Samsung Galaxy S24 Ultra",
      "brand": "Samsung",
      "file_path": "data/samsung/galaxy_s24_ultra.json"
    }
  }
}
```

### Device File Example (`data/samsung/galaxy_s24_ultra.json`)
```json
{
  "name": "Samsung Galaxy S24 Ultra",
  "url": "https://www.gsmarena.com/samsung_galaxy_s24_ultra-12345.php3",
  "scraped_at": "2025-08-07 15:30:45",
  "specifications": {
    "Network": "GSM / CDMA / HSPA / EVDO / LTE / 5G",
    "Dimensions": "162.3 x 79 x 8.6 mm",
    "Weight": "232 g",
    "Display": "6.8\" Dynamic AMOLED 2X",
    "Chipset": "Qualcomm SM8650-AC Snapdragon 8 Gen 3",
    "Memory": "256GB 12GB RAM, 512GB 12GB RAM, 1TB 12GB RAM",
    "Camera": "200 MP main camera"
  },
  "overview": "Premium flagship smartphone with S Pen",
  "images": [
    "https://www.gsmarena.com/image1.jpg",
    "https://www.gsmarena.com/image2.jpg"
  ]
}
```

## Features in Detail

### Rate Limiting Protection
- Uses ScraperAPI to rotate IP addresses
- Configurable delays between requests
- Exponential backoff on failures
- Automatic retry mechanism

### Resume Functionality
- Saves progress automatically every 10 devices
- Resume from exact stopping point
- Preserves existing data and index

### Error Handling
- Graceful handling of network errors
- File system error protection
- Unicode and special character handling
- Comprehensive logging

### File System Safety
- Automatic directory creation
- Safe filename generation
- Handles non-ASCII characters
- Prevents filename conflicts

## Top 13 Brands Targeted

1. Samsung
2. Apple  
3. Xiaomi
4. Oppo
5. vivo
6. Realme
7. OnePlus
8. Google
9. Huawei
10. Honor
11. Motorola
12. Nokia
13. Nothing

## CLI Arguments Reference

### run_scraper.py
- `--data-dir DIR`: Specify data directory (default: 'data')
- `--update-index`: Rebuild index without rescraping
- `--scrape-brand BRAND`: Scrape only specific brand
- `--resume`: Resume from last saved state
- `--verbose, -v`: Enable debug logging
- `--list-brands`: Show available brands

### data_analyzer.py (Deprecated - Use db_cli.py instead)
- `--data-dir DIR`: Specify data directory
- `--stats`: Show scraping statistics
- `--search QUERY`: Search devices by name
- `--brand BRAND`: Show devices for specific brand
- `--spec SPEC`: Find devices with specification
- `--spec-value VALUE`: Match specific spec value
- `--export-summary`: Export data summary
- `--limit N`: Limit number of results (default: 10)

### db_cli.py (Recommended)
- `stats`: Database statistics and performance info
- `search --query QUERY [--brand BRAND]`: Search devices
- `device --name NAME`: Get detailed device information
- `brand --name NAME`: View brand information and devices
- `specs --name SPEC [--value VALUE]`: Search by specifications
- `compare --devices DEVICE1 DEVICE2`: Compare two devices
- `export --format FORMAT --output FILE [--brand BRAND]`: Export data

## Logging

The scraper provides comprehensive logging:

- **Console output**: Progress bars and key information
- **Log file**: Detailed logs saved to `scraper.log`
- **Debug mode**: Use `--verbose` for detailed debugging

## Troubleshooting

**"Rate limited" errors**:
- The scraper handles this automatically with backoff
- Consider increasing `REQUEST_DELAY` in config

**"Failed to fetch" errors**:
- Check internet connection
- Verify ScraperAPI key is valid
- Check ScraperAPI usage limits

**File permission errors**:
- Ensure write permissions to data directory
- Run with appropriate privileges if needed

**Memory issues with large datasets**:
- Use `--scrape-brand` to scrape one brand at a time
- Monitor disk space in data directory

## Development

To extend the scraper:

1. **Add new data fields**: Modify `scrape_device_specs()` in `gsmarena_scraper.py`
2. **Change target brands**: Update `TOP_BRANDS` in `config.py`
3. **Add new analysis**: Extend `GSMArenaDataAnalyzer` class
4. **Custom parsing**: Modify BeautifulSoup selectors for GSMArena structure

## License

This project is for educational and research purposes. Please respect GSMArena's robots.txt and terms of service.

## API Usage

This scraper uses ScraperAPI (https://www.scraperapi.com/) for:
- IP rotation to avoid blocks
- Handling CAPTCHAs automatically
- Geographic targeting
- Request management

The included API key has usage limits. For heavy usage, consider upgrading your ScraperAPI plan.

## Future Enhancements

- ✅ **Database integration** (SQLite) - COMPLETED
- ✅ **Advanced search capabilities** - COMPLETED  
- ✅ **Performance optimization** - COMPLETED
- RESTful API for data access
- Web interface for browsing data
- Price tracking and alerts
- Image downloading and processing
- Specification normalization and categorization
- Export to additional formats (Excel, XML)
- Real-time data synchronization
