# sandbox_telemetry_parse — 2026-12-10 12:22:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3705267 lines=8203
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8187 |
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
| `chromeBrowserPssKb` | {'int': 8187} |
| `chromeGpuPssKb` | {'int': 8187} |
| `chromeOtherPssKb` | {'int': 8187} |
| `chromeProcesses` | {'int': 8187} |
| `chromeProfiles` | {'int': 8187} |
| `chromeRendererMaxPssKb` | {'int': 8187} |
| `chromeRendererPssKb` | {'int': 8187} |
| `chromeRenderers` | {'int': 8187} |
| `chromeTabs` | {'int': 8187} |
| `chromeTabsProbedProfiles` | {'int': 8187} |
| `chromeUtilityPssKb` | {'int': 8187} |
| `desktopPssKb` | {'int': 8187} |
| `hostPssKb` | {'int': 8187} |
| `kind` | {'str': 8187} |
| `memAvailableKb` | {'int': 8187} |
| `memTotalKb` | {'int': 8187} |
| `otherPssKb` | {'int': 8187} |
| `processes` | {'int': 8187} |
| `pssFallbackProcesses` | {'int': 8187} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
