# sandbox_telemetry_parse — 2026-12-10 07:03:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3595663 lines=7961
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7945 |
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
| `chromeBrowserPssKb` | {'int': 7945} |
| `chromeGpuPssKb` | {'int': 7945} |
| `chromeOtherPssKb` | {'int': 7945} |
| `chromeProcesses` | {'int': 7945} |
| `chromeProfiles` | {'int': 7945} |
| `chromeRendererMaxPssKb` | {'int': 7945} |
| `chromeRendererPssKb` | {'int': 7945} |
| `chromeRenderers` | {'int': 7945} |
| `chromeTabs` | {'int': 7945} |
| `chromeTabsProbedProfiles` | {'int': 7945} |
| `chromeUtilityPssKb` | {'int': 7945} |
| `desktopPssKb` | {'int': 7945} |
| `hostPssKb` | {'int': 7945} |
| `kind` | {'str': 7945} |
| `memAvailableKb` | {'int': 7945} |
| `memTotalKb` | {'int': 7945} |
| `otherPssKb` | {'int': 7945} |
| `processes` | {'int': 7945} |
| `pssFallbackProcesses` | {'int': 7945} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
