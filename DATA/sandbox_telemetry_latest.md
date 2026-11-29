# sandbox_telemetry_parse — 2026-11-29 12:25:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1386977 lines=3072
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3064 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 3064} |
| `chromeGpuPssKb` | {'int': 3064} |
| `chromeOtherPssKb` | {'int': 3064} |
| `chromeProcesses` | {'int': 3064} |
| `chromeProfiles` | {'int': 3064} |
| `chromeRendererMaxPssKb` | {'int': 3064} |
| `chromeRendererPssKb` | {'int': 3064} |
| `chromeRenderers` | {'int': 3064} |
| `chromeTabs` | {'int': 3064} |
| `chromeTabsProbedProfiles` | {'int': 3064} |
| `chromeUtilityPssKb` | {'int': 3064} |
| `desktopPssKb` | {'int': 3064} |
| `hostPssKb` | {'int': 3064} |
| `kind` | {'str': 3064} |
| `memAvailableKb` | {'int': 3064} |
| `memTotalKb` | {'int': 3064} |
| `otherPssKb` | {'int': 3064} |
| `processes` | {'int': 3064} |
| `pssFallbackProcesses` | {'int': 3064} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
