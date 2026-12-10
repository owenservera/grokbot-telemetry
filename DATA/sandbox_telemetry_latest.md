# sandbox_telemetry_parse — 2026-12-10 14:04:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3737424 lines=8274
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8258 |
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
| `chromeBrowserPssKb` | {'int': 8258} |
| `chromeGpuPssKb` | {'int': 8258} |
| `chromeOtherPssKb` | {'int': 8258} |
| `chromeProcesses` | {'int': 8258} |
| `chromeProfiles` | {'int': 8258} |
| `chromeRendererMaxPssKb` | {'int': 8258} |
| `chromeRendererPssKb` | {'int': 8258} |
| `chromeRenderers` | {'int': 8258} |
| `chromeTabs` | {'int': 8258} |
| `chromeTabsProbedProfiles` | {'int': 8258} |
| `chromeUtilityPssKb` | {'int': 8258} |
| `desktopPssKb` | {'int': 8258} |
| `hostPssKb` | {'int': 8258} |
| `kind` | {'str': 8258} |
| `memAvailableKb` | {'int': 8258} |
| `memTotalKb` | {'int': 8258} |
| `otherPssKb` | {'int': 8258} |
| `processes` | {'int': 8258} |
| `pssFallbackProcesses` | {'int': 8258} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
