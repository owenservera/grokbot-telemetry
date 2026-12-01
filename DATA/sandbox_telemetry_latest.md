# sandbox_telemetry_parse — 2026-12-01 12:47:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2319818 lines=5134
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5126 |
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
| `chromeBrowserPssKb` | {'int': 5126} |
| `chromeGpuPssKb` | {'int': 5126} |
| `chromeOtherPssKb` | {'int': 5126} |
| `chromeProcesses` | {'int': 5126} |
| `chromeProfiles` | {'int': 5126} |
| `chromeRendererMaxPssKb` | {'int': 5126} |
| `chromeRendererPssKb` | {'int': 5126} |
| `chromeRenderers` | {'int': 5126} |
| `chromeTabs` | {'int': 5126} |
| `chromeTabsProbedProfiles` | {'int': 5126} |
| `chromeUtilityPssKb` | {'int': 5126} |
| `desktopPssKb` | {'int': 5126} |
| `hostPssKb` | {'int': 5126} |
| `kind` | {'str': 5126} |
| `memAvailableKb` | {'int': 5126} |
| `memTotalKb` | {'int': 5126} |
| `otherPssKb` | {'int': 5126} |
| `processes` | {'int': 5126} |
| `pssFallbackProcesses` | {'int': 5126} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
