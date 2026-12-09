# sandbox_telemetry_parse — 2026-12-09 12:29:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3221271 lines=7132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7118 |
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
| `chromeBrowserPssKb` | {'int': 7118} |
| `chromeGpuPssKb` | {'int': 7118} |
| `chromeOtherPssKb` | {'int': 7118} |
| `chromeProcesses` | {'int': 7118} |
| `chromeProfiles` | {'int': 7118} |
| `chromeRendererMaxPssKb` | {'int': 7118} |
| `chromeRendererPssKb` | {'int': 7118} |
| `chromeRenderers` | {'int': 7118} |
| `chromeTabs` | {'int': 7118} |
| `chromeTabsProbedProfiles` | {'int': 7118} |
| `chromeUtilityPssKb` | {'int': 7118} |
| `desktopPssKb` | {'int': 7118} |
| `hostPssKb` | {'int': 7118} |
| `kind` | {'str': 7118} |
| `memAvailableKb` | {'int': 7118} |
| `memTotalKb` | {'int': 7118} |
| `otherPssKb` | {'int': 7118} |
| `processes` | {'int': 7118} |
| `pssFallbackProcesses` | {'int': 7118} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
