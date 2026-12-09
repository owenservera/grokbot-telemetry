# sandbox_telemetry_parse — 2026-12-09 15:43:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3285967 lines=7275
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7261 |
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
| `chromeBrowserPssKb` | {'int': 7261} |
| `chromeGpuPssKb` | {'int': 7261} |
| `chromeOtherPssKb` | {'int': 7261} |
| `chromeProcesses` | {'int': 7261} |
| `chromeProfiles` | {'int': 7261} |
| `chromeRendererMaxPssKb` | {'int': 7261} |
| `chromeRendererPssKb` | {'int': 7261} |
| `chromeRenderers` | {'int': 7261} |
| `chromeTabs` | {'int': 7261} |
| `chromeTabsProbedProfiles` | {'int': 7261} |
| `chromeUtilityPssKb` | {'int': 7261} |
| `desktopPssKb` | {'int': 7261} |
| `hostPssKb` | {'int': 7261} |
| `kind` | {'str': 7261} |
| `memAvailableKb` | {'int': 7261} |
| `memTotalKb` | {'int': 7261} |
| `otherPssKb` | {'int': 7261} |
| `processes` | {'int': 7261} |
| `pssFallbackProcesses` | {'int': 7261} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
