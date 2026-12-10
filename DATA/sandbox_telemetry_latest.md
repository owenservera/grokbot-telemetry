# sandbox_telemetry_parse — 2026-12-10 16:20:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3785889 lines=8381
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8365 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8365} |
| `chromeGpuPssKb` | {'int': 8365} |
| `chromeOtherPssKb` | {'int': 8365} |
| `chromeProcesses` | {'int': 8365} |
| `chromeProfiles` | {'int': 8365} |
| `chromeRendererMaxPssKb` | {'int': 8365} |
| `chromeRendererPssKb` | {'int': 8365} |
| `chromeRenderers` | {'int': 8365} |
| `chromeTabs` | {'int': 8365} |
| `chromeTabsProbedProfiles` | {'int': 8365} |
| `chromeUtilityPssKb` | {'int': 8365} |
| `desktopPssKb` | {'int': 8365} |
| `hostPssKb` | {'int': 8365} |
| `kind` | {'str': 8365} |
| `memAvailableKb` | {'int': 8365} |
| `memTotalKb` | {'int': 8365} |
| `otherPssKb` | {'int': 8365} |
| `processes` | {'int': 8365} |
| `pssFallbackProcesses` | {'int': 8365} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
