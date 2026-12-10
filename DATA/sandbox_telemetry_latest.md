# sandbox_telemetry_parse — 2026-12-10 06:41:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3588416 lines=7945
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7929 |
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
| `chromeBrowserPssKb` | {'int': 7929} |
| `chromeGpuPssKb` | {'int': 7929} |
| `chromeOtherPssKb` | {'int': 7929} |
| `chromeProcesses` | {'int': 7929} |
| `chromeProfiles` | {'int': 7929} |
| `chromeRendererMaxPssKb` | {'int': 7929} |
| `chromeRendererPssKb` | {'int': 7929} |
| `chromeRenderers` | {'int': 7929} |
| `chromeTabs` | {'int': 7929} |
| `chromeTabsProbedProfiles` | {'int': 7929} |
| `chromeUtilityPssKb` | {'int': 7929} |
| `desktopPssKb` | {'int': 7929} |
| `hostPssKb` | {'int': 7929} |
| `kind` | {'str': 7929} |
| `memAvailableKb` | {'int': 7929} |
| `memTotalKb` | {'int': 7929} |
| `otherPssKb` | {'int': 7929} |
| `processes` | {'int': 7929} |
| `pssFallbackProcesses` | {'int': 7929} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
