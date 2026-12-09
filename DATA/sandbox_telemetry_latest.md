# sandbox_telemetry_parse — 2026-12-09 01:21:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3002405 lines=6648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6634 |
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
| `chromeBrowserPssKb` | {'int': 6634} |
| `chromeGpuPssKb` | {'int': 6634} |
| `chromeOtherPssKb` | {'int': 6634} |
| `chromeProcesses` | {'int': 6634} |
| `chromeProfiles` | {'int': 6634} |
| `chromeRendererMaxPssKb` | {'int': 6634} |
| `chromeRendererPssKb` | {'int': 6634} |
| `chromeRenderers` | {'int': 6634} |
| `chromeTabs` | {'int': 6634} |
| `chromeTabsProbedProfiles` | {'int': 6634} |
| `chromeUtilityPssKb` | {'int': 6634} |
| `desktopPssKb` | {'int': 6634} |
| `hostPssKb` | {'int': 6634} |
| `kind` | {'str': 6634} |
| `memAvailableKb` | {'int': 6634} |
| `memTotalKb` | {'int': 6634} |
| `otherPssKb` | {'int': 6634} |
| `processes` | {'int': 6634} |
| `pssFallbackProcesses` | {'int': 6634} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
