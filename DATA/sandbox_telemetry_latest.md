# sandbox_telemetry_parse — 2026-12-01 11:39:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2297218 lines=5084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5076 |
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
| `chromeBrowserPssKb` | {'int': 5076} |
| `chromeGpuPssKb` | {'int': 5076} |
| `chromeOtherPssKb` | {'int': 5076} |
| `chromeProcesses` | {'int': 5076} |
| `chromeProfiles` | {'int': 5076} |
| `chromeRendererMaxPssKb` | {'int': 5076} |
| `chromeRendererPssKb` | {'int': 5076} |
| `chromeRenderers` | {'int': 5076} |
| `chromeTabs` | {'int': 5076} |
| `chromeTabsProbedProfiles` | {'int': 5076} |
| `chromeUtilityPssKb` | {'int': 5076} |
| `desktopPssKb` | {'int': 5076} |
| `hostPssKb` | {'int': 5076} |
| `kind` | {'str': 5076} |
| `memAvailableKb` | {'int': 5076} |
| `memTotalKb` | {'int': 5076} |
| `otherPssKb` | {'int': 5076} |
| `processes` | {'int': 5076} |
| `pssFallbackProcesses` | {'int': 5076} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
