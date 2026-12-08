# sandbox_telemetry_parse — 2026-12-08 17:38:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2851766 lines=6315
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6301 |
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
| `chromeBrowserPssKb` | {'int': 6301} |
| `chromeGpuPssKb` | {'int': 6301} |
| `chromeOtherPssKb` | {'int': 6301} |
| `chromeProcesses` | {'int': 6301} |
| `chromeProfiles` | {'int': 6301} |
| `chromeRendererMaxPssKb` | {'int': 6301} |
| `chromeRendererPssKb` | {'int': 6301} |
| `chromeRenderers` | {'int': 6301} |
| `chromeTabs` | {'int': 6301} |
| `chromeTabsProbedProfiles` | {'int': 6301} |
| `chromeUtilityPssKb` | {'int': 6301} |
| `desktopPssKb` | {'int': 6301} |
| `hostPssKb` | {'int': 6301} |
| `kind` | {'str': 6301} |
| `memAvailableKb` | {'int': 6301} |
| `memTotalKb` | {'int': 6301} |
| `otherPssKb` | {'int': 6301} |
| `processes` | {'int': 6301} |
| `pssFallbackProcesses` | {'int': 6301} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
