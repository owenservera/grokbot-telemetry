# sandbox_telemetry_parse — 2026-12-09 20:19:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3376713 lines=7477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7461 |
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
| `chromeBrowserPssKb` | {'int': 7461} |
| `chromeGpuPssKb` | {'int': 7461} |
| `chromeOtherPssKb` | {'int': 7461} |
| `chromeProcesses` | {'int': 7461} |
| `chromeProfiles` | {'int': 7461} |
| `chromeRendererMaxPssKb` | {'int': 7461} |
| `chromeRendererPssKb` | {'int': 7461} |
| `chromeRenderers` | {'int': 7461} |
| `chromeTabs` | {'int': 7461} |
| `chromeTabsProbedProfiles` | {'int': 7461} |
| `chromeUtilityPssKb` | {'int': 7461} |
| `desktopPssKb` | {'int': 7461} |
| `hostPssKb` | {'int': 7461} |
| `kind` | {'str': 7461} |
| `memAvailableKb` | {'int': 7461} |
| `memTotalKb` | {'int': 7461} |
| `otherPssKb` | {'int': 7461} |
| `processes` | {'int': 7461} |
| `pssFallbackProcesses` | {'int': 7461} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
