# sandbox_telemetry_parse — 2026-12-09 22:39:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3421070 lines=7575
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7559 |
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
| `chromeBrowserPssKb` | {'int': 7559} |
| `chromeGpuPssKb` | {'int': 7559} |
| `chromeOtherPssKb` | {'int': 7559} |
| `chromeProcesses` | {'int': 7559} |
| `chromeProfiles` | {'int': 7559} |
| `chromeRendererMaxPssKb` | {'int': 7559} |
| `chromeRendererPssKb` | {'int': 7559} |
| `chromeRenderers` | {'int': 7559} |
| `chromeTabs` | {'int': 7559} |
| `chromeTabsProbedProfiles` | {'int': 7559} |
| `chromeUtilityPssKb` | {'int': 7559} |
| `desktopPssKb` | {'int': 7559} |
| `hostPssKb` | {'int': 7559} |
| `kind` | {'str': 7559} |
| `memAvailableKb` | {'int': 7559} |
| `memTotalKb` | {'int': 7559} |
| `otherPssKb` | {'int': 7559} |
| `processes` | {'int': 7559} |
| `pssFallbackProcesses` | {'int': 7559} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
