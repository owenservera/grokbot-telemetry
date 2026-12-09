# sandbox_telemetry_parse — 2026-12-09 18:52:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3348174 lines=7414
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7398 |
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
| `chromeBrowserPssKb` | {'int': 7398} |
| `chromeGpuPssKb` | {'int': 7398} |
| `chromeOtherPssKb` | {'int': 7398} |
| `chromeProcesses` | {'int': 7398} |
| `chromeProfiles` | {'int': 7398} |
| `chromeRendererMaxPssKb` | {'int': 7398} |
| `chromeRendererPssKb` | {'int': 7398} |
| `chromeRenderers` | {'int': 7398} |
| `chromeTabs` | {'int': 7398} |
| `chromeTabsProbedProfiles` | {'int': 7398} |
| `chromeUtilityPssKb` | {'int': 7398} |
| `desktopPssKb` | {'int': 7398} |
| `hostPssKb` | {'int': 7398} |
| `kind` | {'str': 7398} |
| `memAvailableKb` | {'int': 7398} |
| `memTotalKb` | {'int': 7398} |
| `otherPssKb` | {'int': 7398} |
| `processes` | {'int': 7398} |
| `pssFallbackProcesses` | {'int': 7398} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
