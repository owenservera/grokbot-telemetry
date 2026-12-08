# sandbox_telemetry_parse — 2026-12-08 21:43:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2927315 lines=6482
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6468 |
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
| `chromeBrowserPssKb` | {'int': 6468} |
| `chromeGpuPssKb` | {'int': 6468} |
| `chromeOtherPssKb` | {'int': 6468} |
| `chromeProcesses` | {'int': 6468} |
| `chromeProfiles` | {'int': 6468} |
| `chromeRendererMaxPssKb` | {'int': 6468} |
| `chromeRendererPssKb` | {'int': 6468} |
| `chromeRenderers` | {'int': 6468} |
| `chromeTabs` | {'int': 6468} |
| `chromeTabsProbedProfiles` | {'int': 6468} |
| `chromeUtilityPssKb` | {'int': 6468} |
| `desktopPssKb` | {'int': 6468} |
| `hostPssKb` | {'int': 6468} |
| `kind` | {'str': 6468} |
| `memAvailableKb` | {'int': 6468} |
| `memTotalKb` | {'int': 6468} |
| `otherPssKb` | {'int': 6468} |
| `processes` | {'int': 6468} |
| `pssFallbackProcesses` | {'int': 6468} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
