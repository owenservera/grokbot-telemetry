# sandbox_telemetry_parse — 2026-12-03 01:38:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=209325 lines=471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 461 |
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
| `chromeBrowserPssKb` | {'int': 461} |
| `chromeGpuPssKb` | {'int': 461} |
| `chromeOtherPssKb` | {'int': 461} |
| `chromeProcesses` | {'int': 461} |
| `chromeProfiles` | {'int': 461} |
| `chromeRendererMaxPssKb` | {'int': 461} |
| `chromeRendererPssKb` | {'int': 461} |
| `chromeRenderers` | {'int': 461} |
| `chromeTabs` | {'int': 461} |
| `chromeTabsProbedProfiles` | {'int': 461} |
| `chromeUtilityPssKb` | {'int': 461} |
| `desktopPssKb` | {'int': 461} |
| `hostPssKb` | {'int': 461} |
| `kind` | {'str': 461} |
| `memAvailableKb` | {'int': 461} |
| `memTotalKb` | {'int': 461} |
| `otherPssKb` | {'int': 461} |
| `processes` | {'int': 461} |
| `pssFallbackProcesses` | {'int': 461} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
