# sandbox_telemetry_parse — 2026-12-08 16:06:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2824893 lines=6254
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6242 |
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
| `chromeBrowserPssKb` | {'int': 6242} |
| `chromeGpuPssKb` | {'int': 6242} |
| `chromeOtherPssKb` | {'int': 6242} |
| `chromeProcesses` | {'int': 6242} |
| `chromeProfiles` | {'int': 6242} |
| `chromeRendererMaxPssKb` | {'int': 6242} |
| `chromeRendererPssKb` | {'int': 6242} |
| `chromeRenderers` | {'int': 6242} |
| `chromeTabs` | {'int': 6242} |
| `chromeTabsProbedProfiles` | {'int': 6242} |
| `chromeUtilityPssKb` | {'int': 6242} |
| `desktopPssKb` | {'int': 6242} |
| `hostPssKb` | {'int': 6242} |
| `kind` | {'str': 6242} |
| `memAvailableKb` | {'int': 6242} |
| `memTotalKb` | {'int': 6242} |
| `otherPssKb` | {'int': 6242} |
| `processes` | {'int': 6242} |
| `pssFallbackProcesses` | {'int': 6242} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
