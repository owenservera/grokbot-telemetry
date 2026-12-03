# sandbox_telemetry_parse — 2026-12-03 20:40:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=578394 lines=1287
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1277 |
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
| `chromeBrowserPssKb` | {'int': 1277} |
| `chromeGpuPssKb` | {'int': 1277} |
| `chromeOtherPssKb` | {'int': 1277} |
| `chromeProcesses` | {'int': 1277} |
| `chromeProfiles` | {'int': 1277} |
| `chromeRendererMaxPssKb` | {'int': 1277} |
| `chromeRendererPssKb` | {'int': 1277} |
| `chromeRenderers` | {'int': 1277} |
| `chromeTabs` | {'int': 1277} |
| `chromeTabsProbedProfiles` | {'int': 1277} |
| `chromeUtilityPssKb` | {'int': 1277} |
| `desktopPssKb` | {'int': 1277} |
| `hostPssKb` | {'int': 1277} |
| `kind` | {'str': 1277} |
| `memAvailableKb` | {'int': 1277} |
| `memTotalKb` | {'int': 1277} |
| `otherPssKb` | {'int': 1277} |
| `processes` | {'int': 1277} |
| `pssFallbackProcesses` | {'int': 1277} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
