# sandbox_telemetry_parse — 2026-12-08 08:57:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2679679 lines=5933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5921 |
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
| `chromeBrowserPssKb` | {'int': 5921} |
| `chromeGpuPssKb` | {'int': 5921} |
| `chromeOtherPssKb` | {'int': 5921} |
| `chromeProcesses` | {'int': 5921} |
| `chromeProfiles` | {'int': 5921} |
| `chromeRendererMaxPssKb` | {'int': 5921} |
| `chromeRendererPssKb` | {'int': 5921} |
| `chromeRenderers` | {'int': 5921} |
| `chromeTabs` | {'int': 5921} |
| `chromeTabsProbedProfiles` | {'int': 5921} |
| `chromeUtilityPssKb` | {'int': 5921} |
| `desktopPssKb` | {'int': 5921} |
| `hostPssKb` | {'int': 5921} |
| `kind` | {'str': 5921} |
| `memAvailableKb` | {'int': 5921} |
| `memTotalKb` | {'int': 5921} |
| `otherPssKb` | {'int': 5921} |
| `processes` | {'int': 5921} |
| `pssFallbackProcesses` | {'int': 5921} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
