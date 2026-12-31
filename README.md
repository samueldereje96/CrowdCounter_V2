# CrowdCounter V2

Count people in a camera feed, record occupancy in SQLite, and watch changes in a Streamlit dashboard. The camera view also simulates room temperature and an AC response. Every ten seconds the app sends a summary to an n8n webhook.

![Streamlit dashboard with current, average and peak counts, temperature, AC state and two time series](docs/images/dashboard.png)

This dashboard uses simulated readings. At the last interval, the count is two and the temperature is 23.2°C. The dashboard shows AC off because the slider is at 26°C.

## Run the camera

Use Python 3.11 with a desktop display. From the repository root, create a virtual environment with `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.

For CPU inference, install the packages used by the camera and dashboard directly. The [pinned environment](requirements.txt) includes CUDA 11.8 builds of PyTorch.

```sh
python -m pip install ultralytics opencv-python requests numpy streamlit streamlit-autorefresh pandas matplotlib
```

1. In [config/settings.py](config/settings.py), set `IP_CAMERA_URL` to a stream URL, video path, or integer `0` for a webcam. Keep `DEVICE` set to `"cpu"` for CPU inference. Set `WEBHOOK_URL` to your own n8n endpoint before running. A failed request is logged and the local write still runs.
2. Create a `models` folder and place the Ultralytics YOLOv8 nano weights at `models/yolov8n.pt`.
3. Run `python main.py`. The window shows bounding boxes, the latest count, a rolling average, the occupancy limit, temperature, and AC state. Press **q** to stop.

## Open the dashboard

Wait for the first ten-second interval to finish. In another terminal, activate the same environment and run

```sh
python -m streamlit run dashboard/app.py
```

The [dashboard](dashboard/app.py) refreshes every two seconds and plots up to 100 recent records. Run `python test.py` to inspect the database schema and first five records.

On Windows, the writer and dashboard both resolve to `data/occupancy.db`. On Linux and macOS, change `DB_PATH` in [data/db.py](data/db.py) to `"data/occupancy.db"` locally before starting the camera. Otherwise the backslash in the writer's path creates a separate file.

## Read the measurements

| Measurement | Meaning |
| --- | --- |
| Current count | People detected on the most recent inference frame. The [detector](src/detector.py) runs every fifth frame at a confidence threshold of 0.4. |
| Camera average | Mean of the last ten detections. The limit flag turns on when this reaches `MAX_OCCUPANCY`, initially 3. |
| Logged average and maximum | Mean and peak over the last ten seconds, counting each frame with its most recent detection result. |
| Temperature | A simulated reading that moves 10% toward 22°C plus 0.5°C per detected person on each frame. |
| AC state | The camera switches on above 23.5°C. The dashboard calculates its own state at or above the slider value, initially 26°C. |

The dashboard colors the maximum red above one person. For the camera's actual limit flag, inspect `limit_exceeded` in the `occupancy_logs` table.

[The webhook](main.py) sends JSON fields `current_count`, `avg_occupancy`, `max_occupancy`, `limit_exceeded`, `temperature` and `ac_on`. SQLite stores the same readings except `ac_on`, along with a UTC timestamp.

For MQTT publishing, see [CrowdCounter V3](https://github.com/samueldereje96/CrowdCounter_V3).
