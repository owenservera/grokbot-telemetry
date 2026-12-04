# sandbox_telemetry_parse — 2026-12-04 02:57:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=697805 lines=1551
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1541 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1541} |
| `chromeGpuPssKb` | {'int': 1541} |
| `chromeOtherPssKb` | {'int': 1541} |
| `chromeProcesses` | {'int': 1541} |
| `chromeProfiles` | {'int': 1541} |
| `chromeRendererMaxPssKb` | {'int': 1541} |
| `chromeRendererPssKb` | {'int': 1541} |
| `chromeRenderers` | {'int': 1541} |
| `chromeTabs` | {'int': 1541} |
| `chromeTabsProbedProfiles` | {'int': 1541} |
| `chromeUtilityPssKb` | {'int': 1541} |
| `desktopPssKb` | {'int': 1541} |
| `hostPssKb` | {'int': 1541} |
| `kind` | {'str': 1541} |
| `memAvailableKb` | {'int': 1541} |
| `memTotalKb` | {'int': 1541} |
| `otherPssKb` | {'int': 1541} |
| `processes` | {'int': 1541} |
| `pssFallbackProcesses` | {'int': 1541} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
