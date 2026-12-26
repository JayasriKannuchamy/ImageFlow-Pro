ImageFlow Pro
A batch photo editor for product listings and portfolio work. Compare a processed photo against its original, then export one image or a numbered ZIP. No API key or separate GPU required.

Try the sample in 60 seconds
1. Select PNG and turn on Remove background for the sample camera.
2. Choose AI · U²-NetP and Transparent. Drag the divider to compare the cutout with the original.
3. Try a solid backdrop, adjust the contrast, then choose Save image.
4. Add two photos, set a filename prefix and choose Download ZIP. Check each output before delivery.
What you can do
Task	Tools
Prepare product photos	AI cutout, plain-colour removal, edge softness, background replacement and blur
Correct an image	Brightness, saturation, contrast, sharpness, rotation and horizontal flip
Prepare a batch	Fit, centre crop, stretch, text watermark and numbered names
Export	PNG, JPEG or WebP, individual download or ZIP
Deploy on Render
Create a Blueprint using render.yaml in the repository root. Select only the Free plan. The build installs Python packages and downloads the verified checkpoint. The service uses one Uvicorn worker. Check /healthz for model availability. The first request after inactivity can take longer.

Public demo previews are sent to the Python server. Use non-sensitive sample photos. Requests are limited to 3 MP output and a 14 MB intermediate PNG. Try Fit inside box at 1600 × 1600 for phone photos. Choose the local launcher below for private work. To run the browser checks against the deployed version, set DEMO_URL to the public HTTPS URL.
Windows quick start
1. Install 64-bit Python 3.12 with the Python launcher and PATH option. Extract the complete project to a writable folder such as Documents.
2. Double-click Start-Windows.bat. First run requires internet for packages and a 4.6 MB U²-NetP checkpoint. The launcher creates a project-local .venv, verifies the checkpoint and starts the server.
3. Visit http://127.0.0.1:8765/ in Chrome or Edge. Keep the terminal open. Wait for AI ready. Do not open web/index.html directly.
4. Close the server with Ctrl+C. Run the same launcher next time. Once installed, processing works offline.
Manual Windows commands
Run inside the extracted project in PowerShell. Virtual environment activation is optional.
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe model_setup.py
.\.venv\Scripts\python.exe server.py
Linux or macOS
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python model_setup.py
.venv/bin/python server.py
First edit
1. Try the camera or drop JPG, PNG or WebP still images. Adding files replaces the sample. Click a thumbnail to switch the preview.
2. Pick PNG for a transparent product image. Enable Remove background, select AI, set Transparent and begin with 0–1 px edge softness. Slide the divider left to inspect the result. Use Solid colour for a catalogue backdrop or Blur original for soft focus. Plain colour removes areas connected to matching corners without a model.
3. Fit preserves proportions without upscaling. Fill crops around the centre. Exact stretches. Original preserves dimensions. Rotation happens after resizing so 90° swaps width and height.
4. Open Adjust & transform for brightness, contrast, saturation, sharpness, horizontal flip and rotation. At 100% each adjustment is neutral. Saturation 0 makes grayscale.
5. Add a text watermark. Set its placement, opacity and colour. Set a prefix such as Catalog. Choose Save image for the selected item or Download ZIP for all images. Every file uses the same settings. Inspect each item before sending it to a client.
6. For compact web copies, try WebP at 82%. PNG uses lossless encoding. JPG fills transparent pixels white. Output size can increase. Reset restores controls. Clear all empties the queue. Refreshing loses edits.
Design and limits
- HTML, CSS and JavaScript provide the responsive editor. Canvas resizes and optionally applies the corner flood fill. A PNG travels to the Python process. The browser applies text, encodes the final file and assembles a ZIP with CRC checks.
- FastAPI validates controls. The Windows launcher listens on loopback. Render serves HTTPS via its proxy. The backend processes images in memory and does not save client photos. The public demo has no user accounts or persistent galleries.
- NumPy prepares a normalized 320 × 320 tensor. ONNX Runtime runs U²-NetP on CPU. Pillow resizes the predicted mask, preserves existing transparency and applies adjustments. The server reuses the model and serializes rendering to limit simultaneous memory use.
- AI predicts a salient foreground. Hair, glass, shadows, fine wires, multiple subjects and low contrast may produce imperfect edges. Check results at full size. Use only still images. Metadata and embedded colour profiles are not preserved. Keep originals.
- Local limit per output is 20 MP, with a 90 MB intermediate PNG limit and approximately 500 MB per ZIP. Start with small batches on low-memory computers. Very large originals can exhaust browser memory before resizing.
Troubleshooting
- AI unavailable? Retry model_setup.py with internet. If GitHub downloads are blocked, download the checkpoint and place it at models/u2netp.onnx. Run model_setup.py to verify. Plain colour mode still works without weights.
- Port busy? Stop the previous server with Ctrl+C. If the browser opens early, refresh once the terminal shows Uvicorn running.
- If a moved virtual environment fails, extract a fresh copy and rerun setup. If ONNX Runtime reports missing Windows DLLs, check the Microsoft Visual C++ x64 runtime.
- If an image fails, remove that item or reduce dimensions before retrying.
Tests and repository
With the server running, use a second terminal at the repository root. For optional browser checks install playwright and pillow, run python -m playwright install chromium and then python tests/browser.py. Set CHROME to a local Chromium executable if needed. The test refreshes preview.png using the sample.

Commit the source, docs, tests, preview and .gitignore. Exclude .venv, models, exports and customer photos. GitHub Pages alone cannot run this Python backend.

Model architecture by the U²-Net authors. ONNX checkpoint distributed via rembg. Weights are downloaded separately. Review third-party terms for your use. Camera sample and promotional test graphic are AI-generated.
