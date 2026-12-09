# sandbox_telemetry_parse — 2026-12-09 02:49:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3031797 lines=6713
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6699 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6699} |
| `chromeGpuPssKb` | {'int': 6699} |
| `chromeOtherPssKb` | {'int': 6699} |
| `chromeProcesses` | {'int': 6699} |
| `chromeProfiles` | {'int': 6699} |
| `chromeRendererMaxPssKb` | {'int': 6699} |
| `chromeRendererPssKb` | {'int': 6699} |
| `chromeRenderers` | {'int': 6699} |
| `chromeTabs` | {'int': 6699} |
| `chromeTabsProbedProfiles` | {'int': 6699} |
| `chromeUtilityPssKb` | {'int': 6699} |
| `desktopPssKb` | {'int': 6699} |
| `hostPssKb` | {'int': 6699} |
| `kind` | {'str': 6699} |
| `memAvailableKb` | {'int': 6699} |
| `memTotalKb` | {'int': 6699} |
| `otherPssKb` | {'int': 6699} |
| `processes` | {'int': 6699} |
| `pssFallbackProcesses` | {'int': 6699} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
