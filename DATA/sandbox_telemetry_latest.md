# sandbox_telemetry_parse — 2026-12-08 21:42:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2926862 lines=6481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6467 |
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
| `chromeBrowserPssKb` | {'int': 6467} |
| `chromeGpuPssKb` | {'int': 6467} |
| `chromeOtherPssKb` | {'int': 6467} |
| `chromeProcesses` | {'int': 6467} |
| `chromeProfiles` | {'int': 6467} |
| `chromeRendererMaxPssKb` | {'int': 6467} |
| `chromeRendererPssKb` | {'int': 6467} |
| `chromeRenderers` | {'int': 6467} |
| `chromeTabs` | {'int': 6467} |
| `chromeTabsProbedProfiles` | {'int': 6467} |
| `chromeUtilityPssKb` | {'int': 6467} |
| `desktopPssKb` | {'int': 6467} |
| `hostPssKb` | {'int': 6467} |
| `kind` | {'str': 6467} |
| `memAvailableKb` | {'int': 6467} |
| `memTotalKb` | {'int': 6467} |
| `otherPssKb` | {'int': 6467} |
| `processes` | {'int': 6467} |
| `pssFallbackProcesses` | {'int': 6467} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
