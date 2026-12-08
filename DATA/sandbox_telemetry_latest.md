# sandbox_telemetry_parse — 2026-12-08 14:55:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2800002 lines=6199
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6187 |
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
| `chromeBrowserPssKb` | {'int': 6187} |
| `chromeGpuPssKb` | {'int': 6187} |
| `chromeOtherPssKb` | {'int': 6187} |
| `chromeProcesses` | {'int': 6187} |
| `chromeProfiles` | {'int': 6187} |
| `chromeRendererMaxPssKb` | {'int': 6187} |
| `chromeRendererPssKb` | {'int': 6187} |
| `chromeRenderers` | {'int': 6187} |
| `chromeTabs` | {'int': 6187} |
| `chromeTabsProbedProfiles` | {'int': 6187} |
| `chromeUtilityPssKb` | {'int': 6187} |
| `desktopPssKb` | {'int': 6187} |
| `hostPssKb` | {'int': 6187} |
| `kind` | {'str': 6187} |
| `memAvailableKb` | {'int': 6187} |
| `memTotalKb` | {'int': 6187} |
| `otherPssKb` | {'int': 6187} |
| `processes` | {'int': 6187} |
| `pssFallbackProcesses` | {'int': 6187} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
