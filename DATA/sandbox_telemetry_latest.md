# sandbox_telemetry_parse — 2026-12-08 21:49:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2929580 lines=6487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6473 |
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
| `chromeBrowserPssKb` | {'int': 6473} |
| `chromeGpuPssKb` | {'int': 6473} |
| `chromeOtherPssKb` | {'int': 6473} |
| `chromeProcesses` | {'int': 6473} |
| `chromeProfiles` | {'int': 6473} |
| `chromeRendererMaxPssKb` | {'int': 6473} |
| `chromeRendererPssKb` | {'int': 6473} |
| `chromeRenderers` | {'int': 6473} |
| `chromeTabs` | {'int': 6473} |
| `chromeTabsProbedProfiles` | {'int': 6473} |
| `chromeUtilityPssKb` | {'int': 6473} |
| `desktopPssKb` | {'int': 6473} |
| `hostPssKb` | {'int': 6473} |
| `kind` | {'str': 6473} |
| `memAvailableKb` | {'int': 6473} |
| `memTotalKb` | {'int': 6473} |
| `otherPssKb` | {'int': 6473} |
| `processes` | {'int': 6473} |
| `pssFallbackProcesses` | {'int': 6473} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
