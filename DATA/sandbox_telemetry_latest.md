# sandbox_telemetry_parse — 2026-12-09 08:57:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3150262 lines=6975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6961 |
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
| `chromeBrowserPssKb` | {'int': 6961} |
| `chromeGpuPssKb` | {'int': 6961} |
| `chromeOtherPssKb` | {'int': 6961} |
| `chromeProcesses` | {'int': 6961} |
| `chromeProfiles` | {'int': 6961} |
| `chromeRendererMaxPssKb` | {'int': 6961} |
| `chromeRendererPssKb` | {'int': 6961} |
| `chromeRenderers` | {'int': 6961} |
| `chromeTabs` | {'int': 6961} |
| `chromeTabsProbedProfiles` | {'int': 6961} |
| `chromeUtilityPssKb` | {'int': 6961} |
| `desktopPssKb` | {'int': 6961} |
| `hostPssKb` | {'int': 6961} |
| `kind` | {'str': 6961} |
| `memAvailableKb` | {'int': 6961} |
| `memTotalKb` | {'int': 6961} |
| `otherPssKb` | {'int': 6961} |
| `processes` | {'int': 6961} |
| `pssFallbackProcesses` | {'int': 6961} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
