# Contributing to Biển Số Việt

Thanks for your interest in improving **Vietnamese License Plate Recognition**!

## Development Setup
1. Fork the repository and create a feature branch (e.g. `feat/improve-ocr` or `fix/camera-stream`).
2. Follow the setup instructions in `README.md` (`setup.ps1` or `pip install -r requirements.txt`).
3. Run existing tests before opening a PR:
   ```bash
   pytest
   ```
4. Open a Pull Request describing your change, affected modules (`app.py`, `recognition.py`, `temporal.py`, `web/`), and test results.

## Reporting Recognition Issues
When reporting misread plates or detection errors, please include sample resolution, lighting/angle notes (avoid uploading sensitive personal info), Python version, and error logs.