# sandbox_telemetry_parse — 2026-12-10 09:57:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3656805 lines=8096
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8080 |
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
| `chromeBrowserPssKb` | {'int': 8080} |
| `chromeGpuPssKb` | {'int': 8080} |
| `chromeOtherPssKb` | {'int': 8080} |
| `chromeProcesses` | {'int': 8080} |
| `chromeProfiles` | {'int': 8080} |
| `chromeRendererMaxPssKb` | {'int': 8080} |
| `chromeRendererPssKb` | {'int': 8080} |
| `chromeRenderers` | {'int': 8080} |
| `chromeTabs` | {'int': 8080} |
| `chromeTabsProbedProfiles` | {'int': 8080} |
| `chromeUtilityPssKb` | {'int': 8080} |
| `desktopPssKb` | {'int': 8080} |
| `hostPssKb` | {'int': 8080} |
| `kind` | {'str': 8080} |
| `memAvailableKb` | {'int': 8080} |
| `memTotalKb` | {'int': 8080} |
| `otherPssKb` | {'int': 8080} |
| `processes` | {'int': 8080} |
| `pssFallbackProcesses` | {'int': 8080} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
