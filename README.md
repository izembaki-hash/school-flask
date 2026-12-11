# Linux Flask: School pickup check

Makes sure the adult collecting a child is on the approved list. I put this together in Python for Linux Flask.

Staff capture a face at the gate and the match runs against the approved guardians.

Face matching is done by the FaceOnLive engine. This project only wires it up.

## How to run it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the recognition service on port 8092 and activate it with your key.
3. Run `REFERENCE_IMAGE=/path/to/ref.jpg python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The Flask app is a thin proxy. Keep the reference photo on the server, not in the browser.

I tested this on a couple of devices only. Your results may differ.
