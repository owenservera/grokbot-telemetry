# sandbox_telemetry_parse — 2026-12-10 08:15:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3621479 lines=8018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8002 |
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
| `chromeBrowserPssKb` | {'int': 8002} |
| `chromeGpuPssKb` | {'int': 8002} |
| `chromeOtherPssKb` | {'int': 8002} |
| `chromeProcesses` | {'int': 8002} |
| `chromeProfiles` | {'int': 8002} |
| `chromeRendererMaxPssKb` | {'int': 8002} |
| `chromeRendererPssKb` | {'int': 8002} |
| `chromeRenderers` | {'int': 8002} |
| `chromeTabs` | {'int': 8002} |
| `chromeTabsProbedProfiles` | {'int': 8002} |
| `chromeUtilityPssKb` | {'int': 8002} |
| `desktopPssKb` | {'int': 8002} |
| `hostPssKb` | {'int': 8002} |
| `kind` | {'str': 8002} |
| `memAvailableKb` | {'int': 8002} |
| `memTotalKb` | {'int': 8002} |
| `otherPssKb` | {'int': 8002} |
| `processes` | {'int': 8002} |
| `pssFallbackProcesses` | {'int': 8002} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
