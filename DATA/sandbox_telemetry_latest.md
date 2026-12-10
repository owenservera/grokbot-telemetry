# sandbox_telemetry_parse — 2026-12-10 10:49:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3672657 lines=8131
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8115 |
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
| `chromeBrowserPssKb` | {'int': 8115} |
| `chromeGpuPssKb` | {'int': 8115} |
| `chromeOtherPssKb` | {'int': 8115} |
| `chromeProcesses` | {'int': 8115} |
| `chromeProfiles` | {'int': 8115} |
| `chromeRendererMaxPssKb` | {'int': 8115} |
| `chromeRendererPssKb` | {'int': 8115} |
| `chromeRenderers` | {'int': 8115} |
| `chromeTabs` | {'int': 8115} |
| `chromeTabsProbedProfiles` | {'int': 8115} |
| `chromeUtilityPssKb` | {'int': 8115} |
| `desktopPssKb` | {'int': 8115} |
| `hostPssKb` | {'int': 8115} |
| `kind` | {'str': 8115} |
| `memAvailableKb` | {'int': 8115} |
| `memTotalKb` | {'int': 8115} |
| `otherPssKb` | {'int': 8115} |
| `processes` | {'int': 8115} |
| `pssFallbackProcesses` | {'int': 8115} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
