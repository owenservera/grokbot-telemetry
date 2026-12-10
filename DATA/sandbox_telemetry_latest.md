# sandbox_telemetry_parse — 2026-12-10 09:51:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3654994 lines=8092
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8076 |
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
| `chromeBrowserPssKb` | {'int': 8076} |
| `chromeGpuPssKb` | {'int': 8076} |
| `chromeOtherPssKb` | {'int': 8076} |
| `chromeProcesses` | {'int': 8076} |
| `chromeProfiles` | {'int': 8076} |
| `chromeRendererMaxPssKb` | {'int': 8076} |
| `chromeRendererPssKb` | {'int': 8076} |
| `chromeRenderers` | {'int': 8076} |
| `chromeTabs` | {'int': 8076} |
| `chromeTabsProbedProfiles` | {'int': 8076} |
| `chromeUtilityPssKb` | {'int': 8076} |
| `desktopPssKb` | {'int': 8076} |
| `hostPssKb` | {'int': 8076} |
| `kind` | {'str': 8076} |
| `memAvailableKb` | {'int': 8076} |
| `memTotalKb` | {'int': 8076} |
| `otherPssKb` | {'int': 8076} |
| `processes` | {'int': 8076} |
| `pssFallbackProcesses` | {'int': 8076} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
