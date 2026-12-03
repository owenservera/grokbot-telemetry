# sandbox_telemetry_parse — 2026-12-03 22:13:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=609606 lines=1356
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1346 |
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
| `chromeBrowserPssKb` | {'int': 1346} |
| `chromeGpuPssKb` | {'int': 1346} |
| `chromeOtherPssKb` | {'int': 1346} |
| `chromeProcesses` | {'int': 1346} |
| `chromeProfiles` | {'int': 1346} |
| `chromeRendererMaxPssKb` | {'int': 1346} |
| `chromeRendererPssKb` | {'int': 1346} |
| `chromeRenderers` | {'int': 1346} |
| `chromeTabs` | {'int': 1346} |
| `chromeTabsProbedProfiles` | {'int': 1346} |
| `chromeUtilityPssKb` | {'int': 1346} |
| `desktopPssKb` | {'int': 1346} |
| `hostPssKb` | {'int': 1346} |
| `kind` | {'str': 1346} |
| `memAvailableKb` | {'int': 1346} |
| `memTotalKb` | {'int': 1346} |
| `otherPssKb` | {'int': 1346} |
| `processes` | {'int': 1346} |
| `pssFallbackProcesses` | {'int': 1346} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
