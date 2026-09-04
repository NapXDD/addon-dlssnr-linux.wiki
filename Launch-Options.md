# Launch Options

Steam launch options for running the add-on under Proton — and why they differ between Proton
builds. Set them in Steam → game → Properties → General → Launch Options.

## The essentials

Two things must be true: Proton exposes **NVAPI/NGX** (so the driver's DLSS stack is reachable),
and Wine loads **ReShade's `dxgi.dll`** from the game folder instead of its builtin.

**Valve Proton** (Steam's built-in Proton versions):

```
PROTON_ENABLE_NVAPI=1 WINEDLLOVERRIDES="dxgi=n,b" %command%
```

**GE-Proton / proton-cachyos**:

```
PROTON_FORCE_NVAPI=1 WINEDLLOVERRIDES="dxgi=n,b" %command%
```

On these builds NVAPI is **on by default**, and `PROTON_ENABLE_NVAPI` does not exist — they only
know `PROTON_FORCE_NVAPI` and `PROTON_DISABLE_NVAPI`. Setting `PROTON_ENABLE_NVAPI=1` there does
nothing (harmlessly). `PROTON_FORCE_NVAPI=1` additionally covers games on the NVAPI blocklist.

| Variable | Valve Proton | GE-Proton / proton-cachyos |
|---|---|---|
| `PROTON_ENABLE_NVAPI=1` | enables NVAPI | **does not exist** (no-op) |
| `PROTON_FORCE_NVAPI=1` | — | forces NVAPI on, even for blocklisted games |
| `PROTON_DISABLE_NVAPI=1` | disables NVAPI | disables NVAPI |

## WINEDLLOVERRIDES

- `dxgi=n,b` — **required.** Loads the native `dxgi.dll` (ReShade) sitting beside the game
  executable; falls back to Wine's builtin if absent.
- `d3dcompiler_47=n,b` — add this (`WINEDLLOVERRIDES="dxgi=n,b;d3dcompiler_47=n,b"`) if you use
  ReShade **effects** and copied ReShade's `d3dcompiler_47.dll` beside the game. Not needed for
  the add-on itself.

## Verifying it worked

After launching, check `ReShade.log` beside the game executable:

- `Registered add-on "DLSSNR Linux"` — ReShade's dxgi loaded and found the add-on.
- `nr-fwd: snippet init => 0x1 (Success)` and `nr-fwd: EvaluateFeature #N => 0x1 (Success)` —
  NVAPI/NGX is exposed and the DLSSNR pass is running.
- `nr-fwd: model nvngx_dlssnr.dll -- version ..., sha256=...` — which model build you're on.

No `[DLSSNR Linux]` lines at all usually means the `dxgi` override is missing; a
`snippet init` failure usually means NVAPI/NGX isn't exposed (wrong variable for your Proton
build) or the model DLL is missing.

## Reporting a crash

When filing an issue, launch with Proton's logging enabled so the crash leaves a trace:

```
PROTON_LOG=1 WINEDEBUG=-all,+seh PROTON_FORCE_NVAPI=1 WINEDLLOVERRIDES="dxgi=n,b" %command%
```

(swap `PROTON_FORCE_NVAPI=1` for `PROTON_ENABLE_NVAPI=1` on Valve Proton). This writes
`steam-<appid>.log` into your home directory; attach it together with `ReShade.log` — especially
the `nr-fwd:` lines, which identify the add-on state and the model build at the time of the
crash.
