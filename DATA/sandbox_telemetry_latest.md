# sandbox_telemetry_parse — 2026-12-10 09:46:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3653183 lines=8088
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8072 |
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
| `chromeBrowserPssKb` | {'int': 8072} |
| `chromeGpuPssKb` | {'int': 8072} |
| `chromeOtherPssKb` | {'int': 8072} |
| `chromeProcesses` | {'int': 8072} |
| `chromeProfiles` | {'int': 8072} |
| `chromeRendererMaxPssKb` | {'int': 8072} |
| `chromeRendererPssKb` | {'int': 8072} |
| `chromeRenderers` | {'int': 8072} |
| `chromeTabs` | {'int': 8072} |
| `chromeTabsProbedProfiles` | {'int': 8072} |
| `chromeUtilityPssKb` | {'int': 8072} |
| `desktopPssKb` | {'int': 8072} |
| `hostPssKb` | {'int': 8072} |
| `kind` | {'str': 8072} |
| `memAvailableKb` | {'int': 8072} |
| `memTotalKb` | {'int': 8072} |
| `otherPssKb` | {'int': 8072} |
| `processes` | {'int': 8072} |
| `pssFallbackProcesses` | {'int': 8072} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
