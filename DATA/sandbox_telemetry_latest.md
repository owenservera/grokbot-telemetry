# sandbox_telemetry_parse — 2026-12-10 19:07:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3841738 lines=8506
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8488 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8488} |
| `chromeGpuPssKb` | {'int': 8488} |
| `chromeOtherPssKb` | {'int': 8488} |
| `chromeProcesses` | {'int': 8488} |
| `chromeProfiles` | {'int': 8488} |
| `chromeRendererMaxPssKb` | {'int': 8488} |
| `chromeRendererPssKb` | {'int': 8488} |
| `chromeRenderers` | {'int': 8488} |
| `chromeTabs` | {'int': 8488} |
| `chromeTabsProbedProfiles` | {'int': 8488} |
| `chromeUtilityPssKb` | {'int': 8488} |
| `desktopPssKb` | {'int': 8488} |
| `hostPssKb` | {'int': 8488} |
| `kind` | {'str': 8488} |
| `memAvailableKb` | {'int': 8488} |
| `memTotalKb` | {'int': 8488} |
| `otherPssKb` | {'int': 8488} |
| `processes` | {'int': 8488} |
| `pssFallbackProcesses` | {'int': 8488} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
