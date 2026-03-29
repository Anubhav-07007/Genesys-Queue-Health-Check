# Genesys-Queue-Health-Check
 This project uses Genesys Cloud CX APIs to extract all available queues from an instance and analyze the **voice alerting timeout in (seconds)** configured for each queue.

## 🚀 Features
- Fetch all queues using Genesys Cloud API
- Extract voice alerting timeout per queue
- Handle large number of queues (400+)
- Export results into CSV format
- Useful for audit and configuration validation

## 🛠️ Tech Stack
- REST API (Genesys Cloud CX)
- Postman / cURL
- JavaScript (for data processing)
- CSV export

## 🔑 API Used
Curl URL : https://api.usw2.pure.cloud/api/v2/routing/queues?pageSize=100&pageNumber={{pageNumber}}

## 📊 Sample Output

| Queue Name | Alerting Timeout (Seconds) |
|-----------|---------------------------|
| Support Queue | 30 |
| Sales Queue | 20 |

## ⚙️ How It Works
1. Generate OAuth token from Genesys Cloud
2. Call the queues API
3. Parse response JSON
4. Extract:
   - Queue Name
   - mediaSettings.call.alertingTimeoutSeconds
5. Convert data into CSV format

## 📁 Example Script

```javascript
let data = pm.response.json().entities;

let csv = "Queue Name,Alerting Timeout\n";

data.forEach(q => {
    csv += `${q.name},${q.mediaSettings?.call?.alertingTimeoutSeconds}\n`;
});

console.log(csv);
