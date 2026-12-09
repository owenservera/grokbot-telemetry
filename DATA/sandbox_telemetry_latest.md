# sandbox_telemetry_parse — 2026-12-09 10:57:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3189604 lines=7062
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7048 |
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
| `chromeBrowserPssKb` | {'int': 7048} |
| `chromeGpuPssKb` | {'int': 7048} |
| `chromeOtherPssKb` | {'int': 7048} |
| `chromeProcesses` | {'int': 7048} |
| `chromeProfiles` | {'int': 7048} |
| `chromeRendererMaxPssKb` | {'int': 7048} |
| `chromeRendererPssKb` | {'int': 7048} |
| `chromeRenderers` | {'int': 7048} |
| `chromeTabs` | {'int': 7048} |
| `chromeTabsProbedProfiles` | {'int': 7048} |
| `chromeUtilityPssKb` | {'int': 7048} |
| `desktopPssKb` | {'int': 7048} |
| `hostPssKb` | {'int': 7048} |
| `kind` | {'str': 7048} |
| `memAvailableKb` | {'int': 7048} |
| `memTotalKb` | {'int': 7048} |
| `otherPssKb` | {'int': 7048} |
| `processes` | {'int': 7048} |
| `pssFallbackProcesses` | {'int': 7048} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
