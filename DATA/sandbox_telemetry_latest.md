# sandbox_telemetry_parse — 2026-12-10 14:03:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3736518 lines=8272
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8256 |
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
| `chromeBrowserPssKb` | {'int': 8256} |
| `chromeGpuPssKb` | {'int': 8256} |
| `chromeOtherPssKb` | {'int': 8256} |
| `chromeProcesses` | {'int': 8256} |
| `chromeProfiles` | {'int': 8256} |
| `chromeRendererMaxPssKb` | {'int': 8256} |
| `chromeRendererPssKb` | {'int': 8256} |
| `chromeRenderers` | {'int': 8256} |
| `chromeTabs` | {'int': 8256} |
| `chromeTabsProbedProfiles` | {'int': 8256} |
| `chromeUtilityPssKb` | {'int': 8256} |
| `desktopPssKb` | {'int': 8256} |
| `hostPssKb` | {'int': 8256} |
| `kind` | {'str': 8256} |
| `memAvailableKb` | {'int': 8256} |
| `memTotalKb` | {'int': 8256} |
| `otherPssKb` | {'int': 8256} |
| `processes` | {'int': 8256} |
| `pssFallbackProcesses` | {'int': 8256} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
