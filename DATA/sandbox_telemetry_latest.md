# sandbox_telemetry_parse — 2026-12-08 16:29:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2835404 lines=6278
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6265 |
| `egress_tunnel` | 8 |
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
| `attempt` | {'int': 8} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 8} |
| `outcome` | {'str': 8} |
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
| `chromeBrowserPssKb` | {'int': 6265} |
| `chromeGpuPssKb` | {'int': 6265} |
| `chromeOtherPssKb` | {'int': 6265} |
| `chromeProcesses` | {'int': 6265} |
| `chromeProfiles` | {'int': 6265} |
| `chromeRendererMaxPssKb` | {'int': 6265} |
| `chromeRendererPssKb` | {'int': 6265} |
| `chromeRenderers` | {'int': 6265} |
| `chromeTabs` | {'int': 6265} |
| `chromeTabsProbedProfiles` | {'int': 6265} |
| `chromeUtilityPssKb` | {'int': 6265} |
| `desktopPssKb` | {'int': 6265} |
| `hostPssKb` | {'int': 6265} |
| `kind` | {'str': 6265} |
| `memAvailableKb` | {'int': 6265} |
| `memTotalKb` | {'int': 6265} |
| `otherPssKb` | {'int': 6265} |
| `processes` | {'int': 6265} |
| `pssFallbackProcesses` | {'int': 6265} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
