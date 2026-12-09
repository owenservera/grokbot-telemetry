# sandbox_telemetry_parse — 2026-12-09 14:53:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3267397 lines=7234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7220 |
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
| `chromeBrowserPssKb` | {'int': 7220} |
| `chromeGpuPssKb` | {'int': 7220} |
| `chromeOtherPssKb` | {'int': 7220} |
| `chromeProcesses` | {'int': 7220} |
| `chromeProfiles` | {'int': 7220} |
| `chromeRendererMaxPssKb` | {'int': 7220} |
| `chromeRendererPssKb` | {'int': 7220} |
| `chromeRenderers` | {'int': 7220} |
| `chromeTabs` | {'int': 7220} |
| `chromeTabsProbedProfiles` | {'int': 7220} |
| `chromeUtilityPssKb` | {'int': 7220} |
| `desktopPssKb` | {'int': 7220} |
| `hostPssKb` | {'int': 7220} |
| `kind` | {'str': 7220} |
| `memAvailableKb` | {'int': 7220} |
| `memTotalKb` | {'int': 7220} |
| `otherPssKb` | {'int': 7220} |
| `processes` | {'int': 7220} |
| `pssFallbackProcesses` | {'int': 7220} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
