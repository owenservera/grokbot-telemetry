# sandbox_telemetry_parse — 2026-11-29 22:05:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1578908 lines=3496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3488 |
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
| `chromeBrowserPssKb` | {'int': 3488} |
| `chromeGpuPssKb` | {'int': 3488} |
| `chromeOtherPssKb` | {'int': 3488} |
| `chromeProcesses` | {'int': 3488} |
| `chromeProfiles` | {'int': 3488} |
| `chromeRendererMaxPssKb` | {'int': 3488} |
| `chromeRendererPssKb` | {'int': 3488} |
| `chromeRenderers` | {'int': 3488} |
| `chromeTabs` | {'int': 3488} |
| `chromeTabsProbedProfiles` | {'int': 3488} |
| `chromeUtilityPssKb` | {'int': 3488} |
| `desktopPssKb` | {'int': 3488} |
| `hostPssKb` | {'int': 3488} |
| `kind` | {'str': 3488} |
| `memAvailableKb` | {'int': 3488} |
| `memTotalKb` | {'int': 3488} |
| `otherPssKb` | {'int': 3488} |
| `processes` | {'int': 3488} |
| `pssFallbackProcesses` | {'int': 3488} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
