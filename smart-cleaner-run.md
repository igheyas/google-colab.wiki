<img width="1710" height="796" alt="image" src="https://github.com/user-attachments/assets/a902e809-4327-471e-9e13-43a20c86a7b3" />
<img width="1132" height="228" alt="image" src="https://github.com/user-attachments/assets/56a023f4-9721-4873-acf7-fa17f9fe3cfa" />

```python
%cd /content
!pwd
!ls -lh
```

<img width="1490" height="358" alt="image" src="https://github.com/user-attachments/assets/efff1127-e621-421b-ba24-a5bc0ff36cb9" />

```python
%cd /content

!pip install -q -r requirements.txt
!pip install -q streamlit pyngrok

print("Dependencies installed.")
```

<img width="1658" height="406" alt="image" src="https://github.com/user-attachments/assets/2e2f273d-24d8-41ac-831b-a3f70b170ae3" />

```python
import os
import subprocess
import time

# Stop existing Streamlit and ngrok processes.
subprocess.run(
    ["pkill", "-f", "streamlit"],
    stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL
)

subprocess.run(
    ["pkill", "-f", "ngrok"],
    stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL
)

# Free the old and new ports by port number.
for port in (8501, 8502):
    subprocess.run(
        ["fuser", "-k", f"{port}/tcp"],
        stdout=subprocess.DEVNULL,
        stderr=subprocess.DEVNULL
    )

time.sleep(2)

print("Old Streamlit/ngrok processes stopped.")
print("Ports 8501 and 8502 were checked and freed.")
```

<img width="1226" height="194" alt="image" src="https://github.com/user-attachments/assets/07db1a9e-b95b-40f7-b1a5-9ee4d956b1e0" />

<img width="1550" height="188" alt="image" src="https://github.com/user-attachments/assets/66ee0291-6219-4339-96c9-3a4924387fc2" />

<img width="1706" height="400" alt="image" src="https://github.com/user-attachments/assets/2de78251-518f-44f4-ba92-6f36ead7f6e9" />

```python
import os
import subprocess

log_file = "/content/streamlit.log"

# Remove the previous log so we cannot accidentally read an old result.
if os.path.exists(log_file):
    os.remove(log_file)

command = [
    "streamlit",
    "run",
    "/content/app.py",
    "--server.address", "0.0.0.0",
    "--server.port", "8502",
    "--server.headless", "true",
    "--browser.gatherUsageStats", "false"
]

with open(log_file, "w") as log:
    streamlit_process = subprocess.Popen(
        command,
        stdout=log,
        stderr=subprocess.STDOUT,
        start_new_session=True
    )

print("Streamlit launch command submitted.")
print("Process ID:", streamlit_process.pid)
print("Port: 8502")
```
<img width="1654" height="346" alt="image" src="https://github.com/user-attachments/assets/f764cc26-c6e0-4234-8323-b80dc7a9f709" />

```python
import time
import urllib.request
import os

health_url = "http://127.0.0.1:8502/_stcore/health"
started = False
last_error = None

for attempt in range(30):
    try:
        with urllib.request.urlopen(health_url, timeout=2) as response:
            body = response.read().decode("utf-8", errors="replace")

        if response.status == 200:
            started = True
            print("Streamlit health response:", body)
            break

    except Exception as exc:
        last_error = exc
        time.sleep(1)

if not started:
    print("\n----- streamlit.log -----")

    if os.path.exists("/content/streamlit.log"):
        with open("/content/streamlit.log", "r", errors="replace") as file:
            print(file.read())
    else:
        print("streamlit.log was not created.")

    raise RuntimeError(
        f"Streamlit did not become healthy on port 8502. "
        f"Last connection error: {last_error}"
    )

print("\nStreamlit started successfully and is listening on port 8502.")

```
<img width="1440" height="484" alt="image" src="https://github.com/user-attachments/assets/e1340d3c-9b62-4719-b4a0-5ea206180e57" />

```python
with open("/content/streamlit.log", "r", errors="replace") as file:
    print(file.read())
```
<img width="1934" height="696" alt="image" src="https://github.com/user-attachments/assets/593b7158-feac-4576-8285-9de75542a477" />

```python
from google.colab import userdata
from pyngrok import ngrok

token = userdata.get("NGROK_TOKEN")

if not token:
    raise ValueError(
        "NGROK_TOKEN was not found in Colab Secrets. "
        "Add it using the key icon in the left sidebar."
    )

ngrok.set_auth_token(token)

print("ngrok authenticated successfully.")

```

<img width="1568" height="358" alt="image" src="https://github.com/user-attachments/assets/3fe7bce9-29ec-4000-adde-3c56d01bc88d" />

```python
from pyngrok import ngrok

# Close tunnels created previously in this runtime.
ngrok.kill()

public_tunnel = ngrok.connect(
    addr=8502,
    proto="http"
)

public_url = public_tunnel.public_url

print("Smart Data Cleaner URL:")
print(public_url)
```

<img width="1482" height="796" alt="image" src="https://github.com/user-attachments/assets/d487f47d-b873-444e-99f7-f2ab61a8ee41" />

```python
import urllib.request

with urllib.request.urlopen(
    "http://127.0.0.1:8502/_stcore/health",
    timeout=5
) as response:
    print("Local Streamlit status:", response.status)
    print("Health response:", response.read().decode())
```

<img width="1170" height="636" alt="image" src="https://github.com/user-attachments/assets/cc1db9fb-6379-4d8b-b9cd-673b66a91a4c" />

```python
from pyngrok import ngrok
import subprocess

ngrok.kill()

subprocess.run(
    ["pkill", "-f", "streamlit"],
    stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL
)

subprocess.run(
    ["fuser", "-k", "8502/tcp"],
    stdout=subprocess.DEVNULL,
    stderr=subprocess.DEVNULL
)

print("ngrok tunnel closed and Streamlit stopped.")
```