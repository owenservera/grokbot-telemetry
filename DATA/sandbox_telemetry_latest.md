# sandbox_telemetry_parse — 2026-12-09 15:08:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3273736 lines=7248
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7234 |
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
| `chromeBrowserPssKb` | {'int': 7234} |
| `chromeGpuPssKb` | {'int': 7234} |
| `chromeOtherPssKb` | {'int': 7234} |
| `chromeProcesses` | {'int': 7234} |
| `chromeProfiles` | {'int': 7234} |
| `chromeRendererMaxPssKb` | {'int': 7234} |
| `chromeRendererPssKb` | {'int': 7234} |
| `chromeRenderers` | {'int': 7234} |
| `chromeTabs` | {'int': 7234} |
| `chromeTabsProbedProfiles` | {'int': 7234} |
| `chromeUtilityPssKb` | {'int': 7234} |
| `desktopPssKb` | {'int': 7234} |
| `hostPssKb` | {'int': 7234} |
| `kind` | {'str': 7234} |
| `memAvailableKb` | {'int': 7234} |
| `memTotalKb` | {'int': 7234} |
| `otherPssKb` | {'int': 7234} |
| `processes` | {'int': 7234} |
| `pssFallbackProcesses` | {'int': 7234} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
