# Retain — Customer churn demo

Retain ranks telecom customers by modeled churn risk and shows agents when a retention offer is recommended.

## Run the demo locally

1. Clone this repository, or use **Code → Download ZIP** on GitHub and unzip it. Keep `retain_demo.html`, `retain_server.py`, and `retain_scored_data.json` together.
2. Open Terminal in the extracted folder. You need Python 3.9 or newer. The demo uses Python's standard library.
3. For live AI explanations, set your own Groq API key in that terminal:

   **macOS or Linux**
   ```sh
   export GROQ_API_KEY="YOUR_GROQ_API_KEY"
   ```

   **Windows PowerShell**
   ```powershell
   $env:GROQ_API_KEY = "YOUR_GROQ_API_KEY"
   ```

   Replace the placeholder with your key. Keep it out of project files. Live explanations also require internet access.
4. Start the server:

   ```sh
   python3 retain_server.py
   ```

   On Windows, use `py -3 retain_server.py`. Leave the terminal open.
5. Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/). Press **Ctrl+C** in Terminal to stop the server.

## Try the demo

1. In **Retention manager**, select **View priority outreach** to jump to **Customer risk rankings**.
2. Leave **Highest risk** selected and open **9300-AGZNL**. Its model score is **93.7%**, above the **70%** offer cutoff.
3. Select **Explain this recommendation** in the **Recommendation brief**. Back in the rankings, try **Lowest risk** to compare with an account that receives standard support.

For a quick preview without Python or an API key, double-click `retain_demo.html`. The dashboard, rankings, lookup, and data-based assistant answers work directly in the browser. Live explanations require the server and a key. The notebook is available for reviewing the modeling work.
