# Frontend source

`../index.html` is the **compiled, standalone** app — open or serve that to run it.

This `src/` folder holds the **editable source**:

- `Risk Intelligence Studio.dc.html` — the design component (markup + logic).
- `support.js` — the small runtime it loads.

To run the source directly (so relative `support.js` resolves), serve the folder
rather than opening via `file://`:

```bash
cd frontend/src
python3 -m http.server 5501
# visit http://localhost:5501/Risk%20Intelligence%20Studio.dc.html
```

Edit the `.dc.html` to change the app, then re-export a standalone `index.html`.
