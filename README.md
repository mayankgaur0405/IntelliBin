# IntelliBin

Streamlit app for real-time waste detection using YOLOv8. The app runs from the `waste-detection` folder and expects model weights in `waste-detection/weights/` (ignored from git to avoid pushing large artifacts).

## Quick start
```bash
cd waste-detection
pip install -r requirements.txt
streamlit run app.py
```

## Notes
- Model files (`*.pt`, `*.onnx`, etc.) and `waste-detection/weights/` are ignored by git; copy your weights there locally.
- Add any Streamlit secrets to `.streamlit/secrets.toml` (also ignored).


