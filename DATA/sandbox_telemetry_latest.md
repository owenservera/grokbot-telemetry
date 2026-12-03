# sandbox_telemetry_parse — 2026-12-03 19:32:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=555312 lines=1236
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1226 |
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
| `chromeBrowserPssKb` | {'int': 1226} |
| `chromeGpuPssKb` | {'int': 1226} |
| `chromeOtherPssKb` | {'int': 1226} |
| `chromeProcesses` | {'int': 1226} |
| `chromeProfiles` | {'int': 1226} |
| `chromeRendererMaxPssKb` | {'int': 1226} |
| `chromeRendererPssKb` | {'int': 1226} |
| `chromeRenderers` | {'int': 1226} |
| `chromeTabs` | {'int': 1226} |
| `chromeTabsProbedProfiles` | {'int': 1226} |
| `chromeUtilityPssKb` | {'int': 1226} |
| `desktopPssKb` | {'int': 1226} |
| `hostPssKb` | {'int': 1226} |
| `kind` | {'str': 1226} |
| `memAvailableKb` | {'int': 1226} |
| `memTotalKb` | {'int': 1226} |
| `otherPssKb` | {'int': 1226} |
| `processes` | {'int': 1226} |
| `pssFallbackProcesses` | {'int': 1226} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
