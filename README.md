# Domain List to GeoSite Converter

A Go tool that converts remote domain lists (like HaGeZi's DNS blocklists) into V2Ray/Xray geosite format (.dat files) for use with routing rules.
Accepts new-line separated domain lists.

## Usage

### Basic Usage

```bash
go run main.go
```

This will:
- Fetch the default domain list from HaGeZi's pro-onlydomains
- Generate `dlc.dat` file in the current directory
- Use "hagezi" as the category name (for referencing in config.json)

### Command Line Options

```bash
go run main.go -h
```

Available flags:
- `-url`: URL to the domain list (default: HaGeZi's pro-onlydomains)
- `-outputname`: Name of the generated .dat file (default: "dlc.dat")
- `-categoryName`: Category name for config.json (default: "hagezi")
- `-outputdir`: Output directory (default: "./")
- `-exportlists`: Export specific lists as plaintext (comma-separated)

### Examples

```bash
# Use a custom domain list
go run main.go -url "https://example.com/domains.txt" -outputname "custom.dat"

# Export as plaintext for debugging
go run main.go -exportlists "hagezi"

# Custom output directory and category
go run main.go -outputdir "./output" -categoryName "blocklist"
```

## Usage in V2Ray/Xray Config

Use the generated geosite file in your routing rules:

```json
{
  "routing": {
    "rules": [
      {
        "domain": ["geosite:hagezi"],
        "type": "field",
        "outboundTag": "block"
      }
    ]
  }
}
```
