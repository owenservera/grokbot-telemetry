# sandbox_telemetry_parse — 2026-12-07 18:03:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2367299 lines=5243
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5231 |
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
| `chromeBrowserPssKb` | {'int': 5231} |
| `chromeGpuPssKb` | {'int': 5231} |
| `chromeOtherPssKb` | {'int': 5231} |
| `chromeProcesses` | {'int': 5231} |
| `chromeProfiles` | {'int': 5231} |
| `chromeRendererMaxPssKb` | {'int': 5231} |
| `chromeRendererPssKb` | {'int': 5231} |
| `chromeRenderers` | {'int': 5231} |
| `chromeTabs` | {'int': 5231} |
| `chromeTabsProbedProfiles` | {'int': 5231} |
| `chromeUtilityPssKb` | {'int': 5231} |
| `desktopPssKb` | {'int': 5231} |
| `hostPssKb` | {'int': 5231} |
| `kind` | {'str': 5231} |
| `memAvailableKb` | {'int': 5231} |
| `memTotalKb` | {'int': 5231} |
| `otherPssKb` | {'int': 5231} |
| `processes` | {'int': 5231} |
| `pssFallbackProcesses` | {'int': 5231} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
