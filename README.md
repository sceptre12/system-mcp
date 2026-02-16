# System Resource Monitor MCP Server

An MCP server that provides Claude with real-time system monitoring capabilities, including CPU, memory, disk, network, battery, internet speed, and connection quality metrics using `systeminformation` and Cloudflare's speed test infrastructure.

![Demo](assets/example-mcp.png)  

## Tools

- **get_cpu_usage**
  - Retrieves the current CPU load as a percentage, including overall and per-core usage.
  - **Inputs**: None
  - **Output**: Text (e.g., `CPU Load: 12.34% (Cores: 10.50, 15.20, 8.90, 14.60%)`)

- **get_memory_usage**
  - Reports total, used, and free memory in GB, plus percentage used.
  - **Inputs**: None
  - **Output**: Text (e.g., `Memory: 65.43% used (7.82GB / 16.00GB)`)

- **get_disk_space**
  - Shows disk usage for the largest drive in GB and percentage.
  - **Inputs**: None
  - **Output**: Text (e.g., `Disk (/): 78.90% used (189.50GB / 250.00GB)`)

- **get_network_usage**
  - Returns real-time network RX/TX rates (KB/s) and total data since boot (MB).
  - **Inputs**: None
  - **Output**: Text (e.g., `Network (eth0): RX: 25.50KB/s, TX: 10.20KB/s (Total: RX 150.34MB, TX 75.89MB)`)

- **get_battery_status**
  - Provides battery charge percentage, charging status, and time remaining (if applicable).
  - **Inputs**: None
  - **Output**: Text (e.g., `Battery: 85% (charging), 120 min remaining` or `No battery detected`)

- **get_internet_speed**
  - Measures internet download speed by testing against Cloudflare's speed test infrastructure at multiple file sizes (5MB, 10MB, 25MB), returning the median result in Mbps.
  - **Inputs**: None
  - **Output**: Text (e.g., `Internet Speed: Download 45.67Mbps`)

- **assess_connection_quality**
  - Performs a quick, lightweight network assessment returning download speed, latency, a quality rating (excellent/good/moderate/slow/critical), and a recommendation for adapting task execution. Much faster than a full speed test.
  - **Inputs**: None
  - **Output**: Text (e.g., `Connection Quality: GOOD\nDownload: 25.30Mbps | Latency: 85ms\nRecommendation: Normal operations. Most tasks can proceed without modification.`)

## Configuration

### Step 1: Clone and Install

Clone this repository:

```bash
git clone git@github.com:sceptre12/system-mcp.git
```

Navigate to the directory and install dependencies:

```bash
cd system-resource-monitor && npm install
```

### Step 2: Build the Project

Compile the TypeScript code:

```bash
npm run build
```

This generates the `dist/index.js` file, ready to run as an MCP server.

### Step 3: Configure Claude Desktop

1. Download Claude Desktop [here](https://claude.ai/download).
2. Add this to your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "system-resource-monitor": {
      "command": "node",
      "args": ["/absolute/path/to/dist/index.js"]
    }
  }
}
```

Access the config file:

```bash
vim ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

*(Adjust the path to `dist/index.js` based on your project location.)*



### Step 4: Testing

Ensure Claude Desktop recognizes the tools by checking for the hammer icon:

![Claude Visual Tools](assets/hammer-mcp.png)

Click the hammer icon to see available tools:

![Available Integration](assets/tools-mcp.png)

If all seven tools (`get_cpu_usage`, `get_memory_usage`, `get_disk_space`, `get_network_usage`, `get_battery_status`, `get_internet_speed`, `assess_connection_quality`) appear, the integration is active. You can now ask questions like:
- "What’s my CPU usage?"
- "How fast is my internet?"
- "Is my connection good enough for large downloads?"

### Step 5: Advanced Customization

- **Internet Speed Test**: All download tests use Cloudflare's speed test infrastructure (`speed.cloudflare.com`). You can modify the `testUrls` array in `index.ts` to adjust file sizes or add additional test endpoints.
- **Connection Quality Thresholds**: The `assessConnectionQuality()` function defines quality tiers based on download speed and latency. Adjust the thresholds in `index.ts` to match your needs.
- **Logging**: Console logs provide detailed test output; disable them in production by removing `console.log` statements.

### Troubleshooting

- **Tool Not Showing**: Verify the server is running (`node dist/index.js`) and the config path is correct.
- **Internet Speed Errors**: Ensure network connectivity and that `speed.cloudflare.com` is accessible. Check console logs for specific failures.
- Refer to the [MCP troubleshooting guide](https://modelcontextprotocol.io/docs/tools/debugging)

## Changes from Upstream

This fork includes the following safety and correctness improvements over the [original repository](https://github.com/abhinav7895/system-mcp):

- **Consolidated speed test infrastructure**: Replaced mixed third-party download sources (Vercel blob storage, OVH) with Cloudflare's speed test endpoints exclusively. This removes dependency on user-controlled or less-reliable hosts that could be changed or compromised.
- **Cache-busting on all speed test requests**: All test URLs now include a timestamp parameter to prevent stale cached responses from skewing results.
- **Removed phantom upload test references**: The original tool descriptions and output text referenced upload speed tests (via Postman Echo) that were never actually implemented. These misleading references have been removed.
- **Fixed package.json bin name**: Corrected the binary entry from `mcp-server-perplexity-ask` (a copy-paste error from a different project) to `system-resource-monitor`.
- **New `assess_connection_quality` tool**: A lightweight, fast network assessment that returns a quality rating and actionable recommendation, ideal for adaptive task planning without running a full speed test.

## License

This MCP server is licensed under the MIT License. You are free to use, modify, and distribute the software under the terms of the MIT License. See the `LICENSE` file for details.
