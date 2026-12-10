# sandbox_telemetry_parse — 2026-12-10 13:54:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3734708 lines=8268
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8252 |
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
| `chromeBrowserPssKb` | {'int': 8252} |
| `chromeGpuPssKb` | {'int': 8252} |
| `chromeOtherPssKb` | {'int': 8252} |
| `chromeProcesses` | {'int': 8252} |
| `chromeProfiles` | {'int': 8252} |
| `chromeRendererMaxPssKb` | {'int': 8252} |
| `chromeRendererPssKb` | {'int': 8252} |
| `chromeRenderers` | {'int': 8252} |
| `chromeTabs` | {'int': 8252} |
| `chromeTabsProbedProfiles` | {'int': 8252} |
| `chromeUtilityPssKb` | {'int': 8252} |
| `desktopPssKb` | {'int': 8252} |
| `hostPssKb` | {'int': 8252} |
| `kind` | {'str': 8252} |
| `memAvailableKb` | {'int': 8252} |
| `memTotalKb` | {'int': 8252} |
| `otherPssKb` | {'int': 8252} |
| `processes` | {'int': 8252} |
| `pssFallbackProcesses` | {'int': 8252} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
