# Draft: upstream pull request for the app-exposure flag

Not opened yet. For review before it goes to `pfalstad/circuitjs1`.
Branch: `DuplexLab/circuitjs1:patches`, one commit on top of `master`
("Expose the app object with ?agent or window.CIRCUITJS_AGENT").

---

**Title:** Expose the app object with `?agent` or `window.CIRCUITJS_AGENT`

**Body:**

`main.ts` already sets `window.__app` when the URL has `?uitest`, so the UI tests can reach the
app object. This extends the same switch to pages that embed the simulator and drive it from
code, without pretending to be a test run:

- `?agent` in the URL, for an iframe or a link, or
- `window.CIRCUITJS_AGENT = true`, set by the embedding page before the simulator's script runs.

Nothing changes when neither is present: `__app` stays undefined, as before. `jsinterface.html`
gets a short paragraph that mentions the flag and says the app object is internal and may change
between versions, so `CircuitJS1` remains the stable interface.

Why: we're building a layer that lets an AI agent work in the same live circuit as the user (read
and replace the circuit through the undo manager, record measurements on each time step, draw
overlays). `CircuitJS1` covers most of the reading, but edits that the user can undo need the
undo manager and the loader, which only the app object has. Today the only way in is `?uitest`,
which reads as a test mode and may grow test-only behavior later.

Tested: built with `npm run build`; loaded `circuitjs.html` plain, with `?agent`, with `?uitest`
and with `window.CIRCUITJS_AGENT = true` set in an init script. `__app` is undefined only in the
plain case.

Happy to rename the flag or drop either form if you prefer something else.
