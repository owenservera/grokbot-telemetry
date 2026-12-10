# sandbox_telemetry_parse — 2026-12-10 08:41:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3630538 lines=8038
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8022 |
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
| `chromeBrowserPssKb` | {'int': 8022} |
| `chromeGpuPssKb` | {'int': 8022} |
| `chromeOtherPssKb` | {'int': 8022} |
| `chromeProcesses` | {'int': 8022} |
| `chromeProfiles` | {'int': 8022} |
| `chromeRendererMaxPssKb` | {'int': 8022} |
| `chromeRendererPssKb` | {'int': 8022} |
| `chromeRenderers` | {'int': 8022} |
| `chromeTabs` | {'int': 8022} |
| `chromeTabsProbedProfiles` | {'int': 8022} |
| `chromeUtilityPssKb` | {'int': 8022} |
| `desktopPssKb` | {'int': 8022} |
| `hostPssKb` | {'int': 8022} |
| `kind` | {'str': 8022} |
| `memAvailableKb` | {'int': 8022} |
| `memTotalKb` | {'int': 8022} |
| `otherPssKb` | {'int': 8022} |
| `processes` | {'int': 8022} |
| `pssFallbackProcesses` | {'int': 8022} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
