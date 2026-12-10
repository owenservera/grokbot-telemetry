# sandbox_telemetry_parse — 2026-12-10 10:31:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3666768 lines=8118
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8102 |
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
| `chromeBrowserPssKb` | {'int': 8102} |
| `chromeGpuPssKb` | {'int': 8102} |
| `chromeOtherPssKb` | {'int': 8102} |
| `chromeProcesses` | {'int': 8102} |
| `chromeProfiles` | {'int': 8102} |
| `chromeRendererMaxPssKb` | {'int': 8102} |
| `chromeRendererPssKb` | {'int': 8102} |
| `chromeRenderers` | {'int': 8102} |
| `chromeTabs` | {'int': 8102} |
| `chromeTabsProbedProfiles` | {'int': 8102} |
| `chromeUtilityPssKb` | {'int': 8102} |
| `desktopPssKb` | {'int': 8102} |
| `hostPssKb` | {'int': 8102} |
| `kind` | {'str': 8102} |
| `memAvailableKb` | {'int': 8102} |
| `memTotalKb` | {'int': 8102} |
| `otherPssKb` | {'int': 8102} |
| `processes` | {'int': 8102} |
| `pssFallbackProcesses` | {'int': 8102} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
