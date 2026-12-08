# sandbox_telemetry_parse — 2026-12-08 21:58:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2933655 lines=6496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6482 |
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
| `chromeBrowserPssKb` | {'int': 6482} |
| `chromeGpuPssKb` | {'int': 6482} |
| `chromeOtherPssKb` | {'int': 6482} |
| `chromeProcesses` | {'int': 6482} |
| `chromeProfiles` | {'int': 6482} |
| `chromeRendererMaxPssKb` | {'int': 6482} |
| `chromeRendererPssKb` | {'int': 6482} |
| `chromeRenderers` | {'int': 6482} |
| `chromeTabs` | {'int': 6482} |
| `chromeTabsProbedProfiles` | {'int': 6482} |
| `chromeUtilityPssKb` | {'int': 6482} |
| `desktopPssKb` | {'int': 6482} |
| `hostPssKb` | {'int': 6482} |
| `kind` | {'str': 6482} |
| `memAvailableKb` | {'int': 6482} |
| `memTotalKb` | {'int': 6482} |
| `otherPssKb` | {'int': 6482} |
| `processes` | {'int': 6482} |
| `pssFallbackProcesses` | {'int': 6482} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
