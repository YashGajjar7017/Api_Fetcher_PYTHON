# IoT Data Fetcher - Documentation

## Overview
This solution provides Python scripts to:
1. **POST** custom parameters to your IoT server
2. **GET** and verify those parameters were set correctly
3. Handle token-based authentication automatically
4. Support SSL certificate verification

## Files Created

### 1. **FetchDataWithParams.py** (Main Module)
Core fetcher class with all functionality.

#### Key Methods:

**`fetch_data(endpoint_name, params=None)`**
- Fetch data from a single endpoint
- Supports GET and POST requests
- Accepts optional parameters

```python
# Example: Fetch with GET
result = fetcher.fetch_data('Get Parameters')

# Example: POST with parameters
result = fetcher.fetch_data('Set Parameters', params={'key': 'value'})
```

**`set_and_verify_parameters(post_endpoint, get_endpoint, parameters)`**
- POST parameters to server
- Automatically verify with GET request
- Returns both POST and GET responses

```python
parameters = {
    "vdinterval": 5,
    "table": 1,
    "parameters": [
        {
            "tagName": "IS-1-0---ASN_31",
            "requestID": 1,
            "dataType": 1,
            "reg": 70,
            "mf": 1.00,
            "vd": 5,
            "Alarm": "false",
            "High": 0,
            "Low": 0
        }
    ]
}

results = fetcher.set_and_verify_parameters(
    post_endpoint='Set Parameters',
    get_endpoint='Get Parameters',
    parameters=parameters
)
```

**`fetch_multiple_endpoints(endpoint_list)`**
- Fetch from multiple endpoints in batch
- Each endpoint can have optional parameters

```python
endpoints = [
    {'name': 'Get Parameters'},
    {'name': 'Broker Status'},
    {'name': 'Login Status (After Login)'}
]

results = fetcher.fetch_multiple_endpoints(endpoints)
```

**`export_results(results, fmt='json', output_dir='.')`**
- Export results to JSON or Excel format
- Automatically generates timestamp in filename

```python
output_file = fetcher.export_results(results, fmt='json')
```

### 2. **FetchDataExamples.py** (Usage Examples)
7+ runnable examples showing different scenarios:
- Simple endpoint fetch
- Fetch with parameters
- Batch fetch from multiple endpoints  
- POST with payload
- **POST and verify with GET** (Example 4b)
- SSL certificate usage
- Custom timeout and credentials
- List available endpoints
- CSV-driven parameter fetching

Run interactively:
```bash
python FetchDataExamples.py
```

### 3. **SetAndVerifyParameters.py** (Quick Start Script)
Production-ready script for your exact workflow:
1. Loads configuration automatically
2. Finds links.json and certificate.pem from current or parent directory
3. Sets custom parameters via POST
4. Verifies with GET request
5. Exports results to JSON

```bash
python SetAndVerifyParameters.py
```

## Configuration Files Required

### `links.json` (Parent Directory)
Contains API endpoint definitions:
```json
[
    {
        "name": "Get Parameters",
        "method": "GET",
        "url": "http://192.168.4.1/api/config/parameters?table=1",
        "type": "token_only_get"
    },
    {
        "name": "Set Parameters",
        "method": "POST",
        "url": "http://192.168.4.1/api/config/parameters",
        "type": "token_and_payload"
    }
]
```

### `certificate.pem` (Optional)
SSL certificate for HTTPS connections.

## Quick Start

### Option 1: Quick Script (Recommended)
```bash
python SetAndVerifyParameters.py
```
This will:
- Automatically find configuration files
- Login to server
- POST your custom parameters
- Verify parameters with GET
- Export results to JSON

### Option 2: Use in Your Code
```python
from FetchDataWithParams import IoTDataFetcher

# Initialize
fetcher = IoTDataFetcher(verify_ssl=True)

# Set and verify parameters
parameters = {
    "vdinterval": 5,
    "table": 1,
    "parameters": [...]
}

results = fetcher.set_and_verify_parameters(
    post_endpoint='Set Parameters',
    get_endpoint='Get Parameters',
    parameters=parameters
)

# Export
fetcher.export_results(results, fmt='json')
```

### Option 3: Interactive Examples
```bash
python FetchDataExamples.py
# Choose option 4b for POST and verify
```

## Features

✅ **Automatic Token Management**
- Handles login automatically
- Manages token lifecycle
- Token errors are caught and reported

✅ **SSL Certificate Support**
- Optional certificate verification
- Automatically finds certificate.pem
- Graceful fallback if cert not found

✅ **Smart File Discovery**
- Looks in current directory
- Checks parent directory
- Supports absolute paths

✅ **Multiple Output Formats**
- JSON export
- Excel export with multiple sheets
- Automatic timestamp in filename

✅ **Error Handling**
- Clear error messages
- Request status reporting
- JSON validation

✅ **POST→GET Verification Pattern**
- Set parameters via POST
- Verify with GET in one call
- Returns both responses for comparison

## Error Troubleshooting

### Error: "links.json not found"
1. Ensure `links.json` exists in parent directory
2. Check file is valid JSON
3. Run script from `Params_Check` folder

### Error: "Login failed"
1. Check username/password (default: admin/admin)
2. Verify server is accessible on http://192.168.4.1
3. Check network connectivity

### Error: "Endpoint not found"
1. Verify endpoint name exists in links.json
2. Check exact endpoint name spelling
3. Use example 7 to list all endpoints

## Example Output

### Configuration Loaded
```
Available endpoints:
  1. Login Status (After Login)
  2. Broker Status
  3. Get Parameters
  4. Set Parameters
  ...
```

### POST Response
```
[LOGIN] Connecting to http://192.168.4.1/api/login
✓ Login successful - Token: 14252...
[REQUEST] POST http://192.168.4.1/api/config/parameters
✓ Response status: 200
```

### GET Verification Response
```
[REQUEST] GET http://192.168.4.1/api/config/parameters?table=1
✓ Response status: 200
```

## Advanced Usage

### Custom Credentials
```python
fetcher = IoTDataFetcher(
    username='your_user',
    password='your_pass'
)
```

### Custom Timeout
```python
fetcher = IoTDataFetcher(timeout=30)  # 30 second timeout
```

### Disable SSL Verification (Testing Only)
```python
fetcher = IoTDataFetcher(verify_ssl=False)
```

### Batch Operations with Different Parameters
```python
operations = [
    {
        'name': 'Set Parameters',
        'params': {
            'vdinterval': 5,
            'table': 1,
            'parameters': [...]
        }
    },
    {
        'name': 'Get Parameters',
        'params': {'table': 1}
    }
]

results = fetcher.fetch_multiple_endpoints(operations)
```

## Parameter Structure Reference

For your custom parameters, use this structure:

```python
{
    "vdinterval": 5,                    # Integer
    "table": 1,                         # Integer
    "parameters": [                     # Array of parameter objects
        {
            "tagName": "IS-1-0---ASN_31",    # String
            "requestID": 1,                  # Integer
            "dataType": 1,                   # Integer
            "reg": 70,                       # Integer
            "mf": 1.00,                      # Float
            "vd": 5,                         # Integer
            "Alarm": "false",                # String: "true" or "false"
            "High": 0,                       # Integer
            "Low": 0                         # Integer
        }
    ]
}
```

## Support

For issues:
1. Check error messages carefully
2. Run example 7 to verify endpoints loaded
3. Check links.json format is valid JSON
4. Review network connectivity to server

---
Generated: 2026-04-14
