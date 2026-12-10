# sandbox_telemetry_parse — 2026-12-10 21:39:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3896086 lines=8626
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8608 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8608} |
| `chromeGpuPssKb` | {'int': 8608} |
| `chromeOtherPssKb` | {'int': 8608} |
| `chromeProcesses` | {'int': 8608} |
| `chromeProfiles` | {'int': 8608} |
| `chromeRendererMaxPssKb` | {'int': 8608} |
| `chromeRendererPssKb` | {'int': 8608} |
| `chromeRenderers` | {'int': 8608} |
| `chromeTabs` | {'int': 8608} |
| `chromeTabsProbedProfiles` | {'int': 8608} |
| `chromeUtilityPssKb` | {'int': 8608} |
| `desktopPssKb` | {'int': 8608} |
| `hostPssKb` | {'int': 8608} |
| `kind` | {'str': 8608} |
| `memAvailableKb` | {'int': 8608} |
| `memTotalKb` | {'int': 8608} |
| `otherPssKb` | {'int': 8608} |
| `processes` | {'int': 8608} |
| `pssFallbackProcesses` | {'int': 8608} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
