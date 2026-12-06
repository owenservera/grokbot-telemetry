# sandbox_telemetry_parse — 2026-12-06 02:32:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1583362 lines=3511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3499 |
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
| `chromeBrowserPssKb` | {'int': 3499} |
| `chromeGpuPssKb` | {'int': 3499} |
| `chromeOtherPssKb` | {'int': 3499} |
| `chromeProcesses` | {'int': 3499} |
| `chromeProfiles` | {'int': 3499} |
| `chromeRendererMaxPssKb` | {'int': 3499} |
| `chromeRendererPssKb` | {'int': 3499} |
| `chromeRenderers` | {'int': 3499} |
| `chromeTabs` | {'int': 3499} |
| `chromeTabsProbedProfiles` | {'int': 3499} |
| `chromeUtilityPssKb` | {'int': 3499} |
| `desktopPssKb` | {'int': 3499} |
| `hostPssKb` | {'int': 3499} |
| `kind` | {'str': 3499} |
| `memAvailableKb` | {'int': 3499} |
| `memTotalKb` | {'int': 3499} |
| `otherPssKb` | {'int': 3499} |
| `processes` | {'int': 3499} |
| `pssFallbackProcesses` | {'int': 3499} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
