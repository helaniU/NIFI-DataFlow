# 🚦 Traffic Fine Data Processing System using Apache NiFi

## 📌 Project Overview
This project demonstrates a data pipeline built using Apache NiFi to automate the ingestion, processing, and storage of traffic fine data. The system efficiently handles incoming fine records, transforms them into a structured format, and routes them to the appropriate storage destination.

---

## ⚙️ What the Flow Does
The NiFi flow processes traffic fine records by:
- Ingesting raw traffic fine data
- Transforming and cleaning the data
- Validating and routing records
- Storing the processed output for further analysis

---

## 📥 Data Source (Input)
The input data consists of traffic fine records in **JSON format**, which may include fields such as:
- Fine ID
- Vehicle number
- Driver name
- Offense type
- Recorded speed
- Speed limit
- Fine amount
- Date
- Location
- Officer ID

Example input is provided in `input.json`.

---

## 🔄 Process Steps (NiFi Flow)

The data pipeline follows these steps:

1. **Ingest Data**
   - `GetFile` / `ListenHTTP` / `GenerateFlowFile`

2. **Parse & Transform**
   - `ConvertRecord`
   - `UpdateRecord`
   - `AttributesToJSON`

3. **Route & Validate**
   - `RouteOnAttribute`
   - `ValidateRecord`

4. **Store Output**
   - `PutFile` (local storage)
   - or `PutDatabaseRecord` (if database is used)

---

## 📤 Output
The processed traffic fine data is stored as:
- Cleaned files in a designated output directory  
  **OR**
- Records inserted into a database table (if configured)

Example output is available in `Output File`.

---

## 🧰 Tools & Technologies Used
- Apache NiFi
- NiFi Processors:
  - GetFile / ListenHTTP / GenerateFlowFile
  - ConvertRecord
  - UpdateRecord
  - RouteOnAttribute
  - ValidateRecord
  - PutFile / PutDatabaseRecord
- JSON data format
- (Optional) SQLite / MySQL for storage

---
## 📊 Project Intro Presentation

You can view the project introduction here:

📁 [Presentation](presentation.pdf)

---

## 📸 Project Screenshots

### 🔹 NiFi Flow Design
![Flow Diagram](nifi-flow.png)

### 🔹 GenerateFlowFile Configuration
![GenerateFlowFile](Processors/generateflowfile.png)

### 🔹 Parse & Transform Configuration
![EvaluateJSONPath](Processors/EvaluateJSONPath.png)

### 🔹 Route & Validate Configuration
![RouteOnAttribute](Processors/RouteOnAttribute.png)

### 🔹 Output Configuration
![PutFile](Processors/PutFile.png)

---
## 📊 Data Provenance

Apache NiFi Data Provenance was used to track the complete lifecycle of each traffic fine record.

It provides visibility into:
- Origin of the data (GenerateFlowFile)
- Transformations applied (RouteOnAttribute, UpdateAttribute)
- Final destination (PutFile)

### 🔍 Provenance Events Observed:
- CREATE → FlowFile generation
- ROUTE → Validation routing
- ATTRIBUTES_MODIFIED → Data enrichment
- SEND → File storage in output directory

### 📸 Evidence:
Screenshots of Data Provenance events are included in the `Data-Provenance` folder.

---
## 📊 Status History Monitoring

NiFi Status History was used to monitor the performance of each processor in the data pipeline.

It provides graphical insights into:
- Number of FlowFiles processed over time
- Data throughput (bytes in/out)
- Processor execution frequency

### 🔍 Key Observations:
- GenerateFlowFile shows continuous FlowFile generation
- RouteOnAttribute filters valid records efficiently
- PutFile confirms successful data storage

### 📸 Evidence:
Status History graphs for key processors are included in the `Status-History` folder.

---

## 🚀 Future Improvements
- Real-time streaming integration
- Database dashboard (e.g., Grafana)
- Kafka integration for scalability

---

## 👩‍💻 Author
Helani Ambalangodage
Computer Engineering Undergraduate