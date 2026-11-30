# sandbox_telemetry_parse — 2026-11-30 09:08:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1791065 lines=3965
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3957 |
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
| `chromeBrowserPssKb` | {'int': 3957} |
| `chromeGpuPssKb` | {'int': 3957} |
| `chromeOtherPssKb` | {'int': 3957} |
| `chromeProcesses` | {'int': 3957} |
| `chromeProfiles` | {'int': 3957} |
| `chromeRendererMaxPssKb` | {'int': 3957} |
| `chromeRendererPssKb` | {'int': 3957} |
| `chromeRenderers` | {'int': 3957} |
| `chromeTabs` | {'int': 3957} |
| `chromeTabsProbedProfiles` | {'int': 3957} |
| `chromeUtilityPssKb` | {'int': 3957} |
| `desktopPssKb` | {'int': 3957} |
| `hostPssKb` | {'int': 3957} |
| `kind` | {'str': 3957} |
| `memAvailableKb` | {'int': 3957} |
| `memTotalKb` | {'int': 3957} |
| `otherPssKb` | {'int': 3957} |
| `processes` | {'int': 3957} |
| `pssFallbackProcesses` | {'int': 3957} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
