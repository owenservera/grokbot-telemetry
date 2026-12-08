# sandbox_telemetry_parse — 2026-12-08 23:30:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2965788 lines=6567
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6553 |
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
| `chromeBrowserPssKb` | {'int': 6553} |
| `chromeGpuPssKb` | {'int': 6553} |
| `chromeOtherPssKb` | {'int': 6553} |
| `chromeProcesses` | {'int': 6553} |
| `chromeProfiles` | {'int': 6553} |
| `chromeRendererMaxPssKb` | {'int': 6553} |
| `chromeRendererPssKb` | {'int': 6553} |
| `chromeRenderers` | {'int': 6553} |
| `chromeTabs` | {'int': 6553} |
| `chromeTabsProbedProfiles` | {'int': 6553} |
| `chromeUtilityPssKb` | {'int': 6553} |
| `desktopPssKb` | {'int': 6553} |
| `hostPssKb` | {'int': 6553} |
| `kind` | {'str': 6553} |
| `memAvailableKb` | {'int': 6553} |
| `memTotalKb` | {'int': 6553} |
| `otherPssKb` | {'int': 6553} |
| `processes` | {'int': 6553} |
| `pssFallbackProcesses` | {'int': 6553} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
