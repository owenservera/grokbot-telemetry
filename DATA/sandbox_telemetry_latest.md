# sandbox_telemetry_parse — 2026-12-01 13:13:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2329312 lines=5155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5147 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 5147} |
| `chromeGpuPssKb` | {'int': 5147} |
| `chromeOtherPssKb` | {'int': 5147} |
| `chromeProcesses` | {'int': 5147} |
| `chromeProfiles` | {'int': 5147} |
| `chromeRendererMaxPssKb` | {'int': 5147} |
| `chromeRendererPssKb` | {'int': 5147} |
| `chromeRenderers` | {'int': 5147} |
| `chromeTabs` | {'int': 5147} |
| `chromeTabsProbedProfiles` | {'int': 5147} |
| `chromeUtilityPssKb` | {'int': 5147} |
| `desktopPssKb` | {'int': 5147} |
| `hostPssKb` | {'int': 5147} |
| `kind` | {'str': 5147} |
| `memAvailableKb` | {'int': 5147} |
| `memTotalKb` | {'int': 5147} |
| `otherPssKb` | {'int': 5147} |
| `processes` | {'int': 5147} |
| `pssFallbackProcesses` | {'int': 5147} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
