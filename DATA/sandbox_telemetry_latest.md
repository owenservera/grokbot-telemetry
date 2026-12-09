# sandbox_telemetry_parse — 2026-12-09 01:29:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3004665 lines=6653
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6639 |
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
| `chromeBrowserPssKb` | {'int': 6639} |
| `chromeGpuPssKb` | {'int': 6639} |
| `chromeOtherPssKb` | {'int': 6639} |
| `chromeProcesses` | {'int': 6639} |
| `chromeProfiles` | {'int': 6639} |
| `chromeRendererMaxPssKb` | {'int': 6639} |
| `chromeRendererPssKb` | {'int': 6639} |
| `chromeRenderers` | {'int': 6639} |
| `chromeTabs` | {'int': 6639} |
| `chromeTabsProbedProfiles` | {'int': 6639} |
| `chromeUtilityPssKb` | {'int': 6639} |
| `desktopPssKb` | {'int': 6639} |
| `hostPssKb` | {'int': 6639} |
| `kind` | {'str': 6639} |
| `memAvailableKb` | {'int': 6639} |
| `memTotalKb` | {'int': 6639} |
| `otherPssKb` | {'int': 6639} |
| `processes` | {'int': 6639} |
| `pssFallbackProcesses` | {'int': 6639} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
