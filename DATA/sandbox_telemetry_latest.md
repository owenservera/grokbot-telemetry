# sandbox_telemetry_parse — 2026-12-01 21:11:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2471486 lines=5471
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5461 |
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
| `chromeBrowserPssKb` | {'int': 5461} |
| `chromeGpuPssKb` | {'int': 5461} |
| `chromeOtherPssKb` | {'int': 5461} |
| `chromeProcesses` | {'int': 5461} |
| `chromeProfiles` | {'int': 5461} |
| `chromeRendererMaxPssKb` | {'int': 5461} |
| `chromeRendererPssKb` | {'int': 5461} |
| `chromeRenderers` | {'int': 5461} |
| `chromeTabs` | {'int': 5461} |
| `chromeTabsProbedProfiles` | {'int': 5461} |
| `chromeUtilityPssKb` | {'int': 5461} |
| `desktopPssKb` | {'int': 5461} |
| `hostPssKb` | {'int': 5461} |
| `kind` | {'str': 5461} |
| `memAvailableKb` | {'int': 5461} |
| `memTotalKb` | {'int': 5461} |
| `otherPssKb` | {'int': 5461} |
| `processes` | {'int': 5461} |
| `pssFallbackProcesses` | {'int': 5461} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
