# sandbox_telemetry_parse — 2026-12-10 15:10:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3761884 lines=8328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8312 |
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
| `chromeBrowserPssKb` | {'int': 8312} |
| `chromeGpuPssKb` | {'int': 8312} |
| `chromeOtherPssKb` | {'int': 8312} |
| `chromeProcesses` | {'int': 8312} |
| `chromeProfiles` | {'int': 8312} |
| `chromeRendererMaxPssKb` | {'int': 8312} |
| `chromeRendererPssKb` | {'int': 8312} |
| `chromeRenderers` | {'int': 8312} |
| `chromeTabs` | {'int': 8312} |
| `chromeTabsProbedProfiles` | {'int': 8312} |
| `chromeUtilityPssKb` | {'int': 8312} |
| `desktopPssKb` | {'int': 8312} |
| `hostPssKb` | {'int': 8312} |
| `kind` | {'str': 8312} |
| `memAvailableKb` | {'int': 8312} |
| `memTotalKb` | {'int': 8312} |
| `otherPssKb` | {'int': 8312} |
| `processes` | {'int': 8312} |
| `pssFallbackProcesses` | {'int': 8312} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
