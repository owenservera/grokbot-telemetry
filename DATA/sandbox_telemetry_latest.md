# sandbox_telemetry_parse — 2026-12-10 01:06:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3468107 lines=7679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7663 |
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
| `chromeBrowserPssKb` | {'int': 7663} |
| `chromeGpuPssKb` | {'int': 7663} |
| `chromeOtherPssKb` | {'int': 7663} |
| `chromeProcesses` | {'int': 7663} |
| `chromeProfiles` | {'int': 7663} |
| `chromeRendererMaxPssKb` | {'int': 7663} |
| `chromeRendererPssKb` | {'int': 7663} |
| `chromeRenderers` | {'int': 7663} |
| `chromeTabs` | {'int': 7663} |
| `chromeTabsProbedProfiles` | {'int': 7663} |
| `chromeUtilityPssKb` | {'int': 7663} |
| `desktopPssKb` | {'int': 7663} |
| `hostPssKb` | {'int': 7663} |
| `kind` | {'str': 7663} |
| `memAvailableKb` | {'int': 7663} |
| `memTotalKb` | {'int': 7663} |
| `otherPssKb` | {'int': 7663} |
| `processes` | {'int': 7663} |
| `pssFallbackProcesses` | {'int': 7663} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
