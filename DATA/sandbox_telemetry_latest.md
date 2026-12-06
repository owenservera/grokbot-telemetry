# sandbox_telemetry_parse — 2026-12-06 01:39:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1567080 lines=3475
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3463 |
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
| `chromeBrowserPssKb` | {'int': 3463} |
| `chromeGpuPssKb` | {'int': 3463} |
| `chromeOtherPssKb` | {'int': 3463} |
| `chromeProcesses` | {'int': 3463} |
| `chromeProfiles` | {'int': 3463} |
| `chromeRendererMaxPssKb` | {'int': 3463} |
| `chromeRendererPssKb` | {'int': 3463} |
| `chromeRenderers` | {'int': 3463} |
| `chromeTabs` | {'int': 3463} |
| `chromeTabsProbedProfiles` | {'int': 3463} |
| `chromeUtilityPssKb` | {'int': 3463} |
| `desktopPssKb` | {'int': 3463} |
| `hostPssKb` | {'int': 3463} |
| `kind` | {'str': 3463} |
| `memAvailableKb` | {'int': 3463} |
| `memTotalKb` | {'int': 3463} |
| `otherPssKb` | {'int': 3463} |
| `processes` | {'int': 3463} |
| `pssFallbackProcesses` | {'int': 3463} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
