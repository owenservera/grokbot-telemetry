# sandbox_telemetry_parse — 2026-12-10 10:35:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3668580 lines=8122
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8106 |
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
| `chromeBrowserPssKb` | {'int': 8106} |
| `chromeGpuPssKb` | {'int': 8106} |
| `chromeOtherPssKb` | {'int': 8106} |
| `chromeProcesses` | {'int': 8106} |
| `chromeProfiles` | {'int': 8106} |
| `chromeRendererMaxPssKb` | {'int': 8106} |
| `chromeRendererPssKb` | {'int': 8106} |
| `chromeRenderers` | {'int': 8106} |
| `chromeTabs` | {'int': 8106} |
| `chromeTabsProbedProfiles` | {'int': 8106} |
| `chromeUtilityPssKb` | {'int': 8106} |
| `desktopPssKb` | {'int': 8106} |
| `hostPssKb` | {'int': 8106} |
| `kind` | {'str': 8106} |
| `memAvailableKb` | {'int': 8106} |
| `memTotalKb` | {'int': 8106} |
| `otherPssKb` | {'int': 8106} |
| `processes` | {'int': 8106} |
| `pssFallbackProcesses` | {'int': 8106} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
