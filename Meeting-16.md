# **Week 16 – Report Exports & Background Processing**

## **Martín**

✅ **Developed** PDF and CSV export endpoints in the Reports app.

✅ **Integrated** background task queue (RQ) to offload heavy report generation.

❗ **Challenge:** Large exports (>50MB) still block the web worker thread.

📌 **Plan:** Chunk file streams and enable pagination or file splitting by Thursday.

## **Alberto**

✅ **Added** progress indicators in the UI for long-running exports.

❗ **Challenge:** Users on slow connections see timeout errors after 30s.

📌 **Plan:** Implement AJAX polling with reconnect logic and increase server timeout.