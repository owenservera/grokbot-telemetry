# sandbox_telemetry_parse — 2026-12-09 22:57:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3426503 lines=7587
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7571 |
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
| `chromeBrowserPssKb` | {'int': 7571} |
| `chromeGpuPssKb` | {'int': 7571} |
| `chromeOtherPssKb` | {'int': 7571} |
| `chromeProcesses` | {'int': 7571} |
| `chromeProfiles` | {'int': 7571} |
| `chromeRendererMaxPssKb` | {'int': 7571} |
| `chromeRendererPssKb` | {'int': 7571} |
| `chromeRenderers` | {'int': 7571} |
| `chromeTabs` | {'int': 7571} |
| `chromeTabsProbedProfiles` | {'int': 7571} |
| `chromeUtilityPssKb` | {'int': 7571} |
| `desktopPssKb` | {'int': 7571} |
| `hostPssKb` | {'int': 7571} |
| `kind` | {'str': 7571} |
| `memAvailableKb` | {'int': 7571} |
| `memTotalKb` | {'int': 7571} |
| `otherPssKb` | {'int': 7571} |
| `processes` | {'int': 7571} |
| `pssFallbackProcesses` | {'int': 7571} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
