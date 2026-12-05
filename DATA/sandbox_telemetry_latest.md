# sandbox_telemetry_parse — 2026-12-05 11:30:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1303879 lines=2893
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2881 |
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
| `chromeBrowserPssKb` | {'int': 2881} |
| `chromeGpuPssKb` | {'int': 2881} |
| `chromeOtherPssKb` | {'int': 2881} |
| `chromeProcesses` | {'int': 2881} |
| `chromeProfiles` | {'int': 2881} |
| `chromeRendererMaxPssKb` | {'int': 2881} |
| `chromeRendererPssKb` | {'int': 2881} |
| `chromeRenderers` | {'int': 2881} |
| `chromeTabs` | {'int': 2881} |
| `chromeTabsProbedProfiles` | {'int': 2881} |
| `chromeUtilityPssKb` | {'int': 2881} |
| `desktopPssKb` | {'int': 2881} |
| `hostPssKb` | {'int': 2881} |
| `kind` | {'str': 2881} |
| `memAvailableKb` | {'int': 2881} |
| `memTotalKb` | {'int': 2881} |
| `otherPssKb` | {'int': 2881} |
| `processes` | {'int': 2881} |
| `pssFallbackProcesses` | {'int': 2881} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
