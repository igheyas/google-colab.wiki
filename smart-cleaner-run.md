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
