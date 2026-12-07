# sandbox_telemetry_parse — 2026-12-07 06:18:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2117300 lines=4691
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4679 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4679} |
| `chromeGpuPssKb` | {'int': 4679} |
| `chromeOtherPssKb` | {'int': 4679} |
| `chromeProcesses` | {'int': 4679} |
| `chromeProfiles` | {'int': 4679} |
| `chromeRendererMaxPssKb` | {'int': 4679} |
| `chromeRendererPssKb` | {'int': 4679} |
| `chromeRenderers` | {'int': 4679} |
| `chromeTabs` | {'int': 4679} |
| `chromeTabsProbedProfiles` | {'int': 4679} |
| `chromeUtilityPssKb` | {'int': 4679} |
| `desktopPssKb` | {'int': 4679} |
| `hostPssKb` | {'int': 4679} |
| `kind` | {'str': 4679} |
| `memAvailableKb` | {'int': 4679} |
| `memTotalKb` | {'int': 4679} |
| `otherPssKb` | {'int': 4679} |
| `processes` | {'int': 4679} |
| `pssFallbackProcesses` | {'int': 4679} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
