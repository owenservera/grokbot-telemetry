# sandbox_telemetry_parse — 2026-12-05 15:46:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1379403 lines=3060
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3048 |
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
| `chromeBrowserPssKb` | {'int': 3048} |
| `chromeGpuPssKb` | {'int': 3048} |
| `chromeOtherPssKb` | {'int': 3048} |
| `chromeProcesses` | {'int': 3048} |
| `chromeProfiles` | {'int': 3048} |
| `chromeRendererMaxPssKb` | {'int': 3048} |
| `chromeRendererPssKb` | {'int': 3048} |
| `chromeRenderers` | {'int': 3048} |
| `chromeTabs` | {'int': 3048} |
| `chromeTabsProbedProfiles` | {'int': 3048} |
| `chromeUtilityPssKb` | {'int': 3048} |
| `desktopPssKb` | {'int': 3048} |
| `hostPssKb` | {'int': 3048} |
| `kind` | {'str': 3048} |
| `memAvailableKb` | {'int': 3048} |
| `memTotalKb` | {'int': 3048} |
| `otherPssKb` | {'int': 3048} |
| `processes` | {'int': 3048} |
| `pssFallbackProcesses` | {'int': 3048} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
