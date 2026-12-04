# sandbox_telemetry_parse — 2026-12-04 02:25:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=690567 lines=1535
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1525 |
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
| `chromeBrowserPssKb` | {'int': 1525} |
| `chromeGpuPssKb` | {'int': 1525} |
| `chromeOtherPssKb` | {'int': 1525} |
| `chromeProcesses` | {'int': 1525} |
| `chromeProfiles` | {'int': 1525} |
| `chromeRendererMaxPssKb` | {'int': 1525} |
| `chromeRendererPssKb` | {'int': 1525} |
| `chromeRenderers` | {'int': 1525} |
| `chromeTabs` | {'int': 1525} |
| `chromeTabsProbedProfiles` | {'int': 1525} |
| `chromeUtilityPssKb` | {'int': 1525} |
| `desktopPssKb` | {'int': 1525} |
| `hostPssKb` | {'int': 1525} |
| `kind` | {'str': 1525} |
| `memAvailableKb` | {'int': 1525} |
| `memTotalKb` | {'int': 1525} |
| `otherPssKb` | {'int': 1525} |
| `processes` | {'int': 1525} |
| `pssFallbackProcesses` | {'int': 1525} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
