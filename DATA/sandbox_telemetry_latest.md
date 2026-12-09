# sandbox_telemetry_parse — 2026-12-09 17:51:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3330054 lines=7374
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7358 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7358} |
| `chromeGpuPssKb` | {'int': 7358} |
| `chromeOtherPssKb` | {'int': 7358} |
| `chromeProcesses` | {'int': 7358} |
| `chromeProfiles` | {'int': 7358} |
| `chromeRendererMaxPssKb` | {'int': 7358} |
| `chromeRendererPssKb` | {'int': 7358} |
| `chromeRenderers` | {'int': 7358} |
| `chromeTabs` | {'int': 7358} |
| `chromeTabsProbedProfiles` | {'int': 7358} |
| `chromeUtilityPssKb` | {'int': 7358} |
| `desktopPssKb` | {'int': 7358} |
| `hostPssKb` | {'int': 7358} |
| `kind` | {'str': 7358} |
| `memAvailableKb` | {'int': 7358} |
| `memTotalKb` | {'int': 7358} |
| `otherPssKb` | {'int': 7358} |
| `processes` | {'int': 7358} |
| `pssFallbackProcesses` | {'int': 7358} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
