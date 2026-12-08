# sandbox_telemetry_parse — 2026-12-08 16:19:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2830782 lines=6267
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6255 |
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
| `chromeBrowserPssKb` | {'int': 6255} |
| `chromeGpuPssKb` | {'int': 6255} |
| `chromeOtherPssKb` | {'int': 6255} |
| `chromeProcesses` | {'int': 6255} |
| `chromeProfiles` | {'int': 6255} |
| `chromeRendererMaxPssKb` | {'int': 6255} |
| `chromeRendererPssKb` | {'int': 6255} |
| `chromeRenderers` | {'int': 6255} |
| `chromeTabs` | {'int': 6255} |
| `chromeTabsProbedProfiles` | {'int': 6255} |
| `chromeUtilityPssKb` | {'int': 6255} |
| `desktopPssKb` | {'int': 6255} |
| `hostPssKb` | {'int': 6255} |
| `kind` | {'str': 6255} |
| `memAvailableKb` | {'int': 6255} |
| `memTotalKb` | {'int': 6255} |
| `otherPssKb` | {'int': 6255} |
| `processes` | {'int': 6255} |
| `pssFallbackProcesses` | {'int': 6255} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
