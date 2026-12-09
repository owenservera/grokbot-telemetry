# sandbox_telemetry_parse — 2026-12-09 01:49:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3012354 lines=6670
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6656 |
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
| `chromeBrowserPssKb` | {'int': 6656} |
| `chromeGpuPssKb` | {'int': 6656} |
| `chromeOtherPssKb` | {'int': 6656} |
| `chromeProcesses` | {'int': 6656} |
| `chromeProfiles` | {'int': 6656} |
| `chromeRendererMaxPssKb` | {'int': 6656} |
| `chromeRendererPssKb` | {'int': 6656} |
| `chromeRenderers` | {'int': 6656} |
| `chromeTabs` | {'int': 6656} |
| `chromeTabsProbedProfiles` | {'int': 6656} |
| `chromeUtilityPssKb` | {'int': 6656} |
| `desktopPssKb` | {'int': 6656} |
| `hostPssKb` | {'int': 6656} |
| `kind` | {'str': 6656} |
| `memAvailableKb` | {'int': 6656} |
| `memTotalKb` | {'int': 6656} |
| `otherPssKb` | {'int': 6656} |
| `processes` | {'int': 6656} |
| `pssFallbackProcesses` | {'int': 6656} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
