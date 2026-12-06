# sandbox_telemetry_parse — 2026-12-06 04:14:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1615022 lines=3581
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3569 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3569} |
| `chromeGpuPssKb` | {'int': 3569} |
| `chromeOtherPssKb` | {'int': 3569} |
| `chromeProcesses` | {'int': 3569} |
| `chromeProfiles` | {'int': 3569} |
| `chromeRendererMaxPssKb` | {'int': 3569} |
| `chromeRendererPssKb` | {'int': 3569} |
| `chromeRenderers` | {'int': 3569} |
| `chromeTabs` | {'int': 3569} |
| `chromeTabsProbedProfiles` | {'int': 3569} |
| `chromeUtilityPssKb` | {'int': 3569} |
| `desktopPssKb` | {'int': 3569} |
| `hostPssKb` | {'int': 3569} |
| `kind` | {'str': 3569} |
| `memAvailableKb` | {'int': 3569} |
| `memTotalKb` | {'int': 3569} |
| `otherPssKb` | {'int': 3569} |
| `processes` | {'int': 3569} |
| `pssFallbackProcesses` | {'int': 3569} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
