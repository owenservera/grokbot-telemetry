# sandbox_telemetry_parse — 2026-12-09 00:06:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2977093 lines=6592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6578 |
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
| `chromeBrowserPssKb` | {'int': 6578} |
| `chromeGpuPssKb` | {'int': 6578} |
| `chromeOtherPssKb` | {'int': 6578} |
| `chromeProcesses` | {'int': 6578} |
| `chromeProfiles` | {'int': 6578} |
| `chromeRendererMaxPssKb` | {'int': 6578} |
| `chromeRendererPssKb` | {'int': 6578} |
| `chromeRenderers` | {'int': 6578} |
| `chromeTabs` | {'int': 6578} |
| `chromeTabsProbedProfiles` | {'int': 6578} |
| `chromeUtilityPssKb` | {'int': 6578} |
| `desktopPssKb` | {'int': 6578} |
| `hostPssKb` | {'int': 6578} |
| `kind` | {'str': 6578} |
| `memAvailableKb` | {'int': 6578} |
| `memTotalKb` | {'int': 6578} |
| `otherPssKb` | {'int': 6578} |
| `processes` | {'int': 6578} |
| `pssFallbackProcesses` | {'int': 6578} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
