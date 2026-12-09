# sandbox_telemetry_parse — 2026-12-09 02:24:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3022753 lines=6693
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6679 |
| `egress_tunnel` | 9 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6679} |
| `chromeGpuPssKb` | {'int': 6679} |
| `chromeOtherPssKb` | {'int': 6679} |
| `chromeProcesses` | {'int': 6679} |
| `chromeProfiles` | {'int': 6679} |
| `chromeRendererMaxPssKb` | {'int': 6679} |
| `chromeRendererPssKb` | {'int': 6679} |
| `chromeRenderers` | {'int': 6679} |
| `chromeTabs` | {'int': 6679} |
| `chromeTabsProbedProfiles` | {'int': 6679} |
| `chromeUtilityPssKb` | {'int': 6679} |
| `desktopPssKb` | {'int': 6679} |
| `hostPssKb` | {'int': 6679} |
| `kind` | {'str': 6679} |
| `memAvailableKb` | {'int': 6679} |
| `memTotalKb` | {'int': 6679} |
| `otherPssKb` | {'int': 6679} |
| `processes` | {'int': 6679} |
| `pssFallbackProcesses` | {'int': 6679} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
