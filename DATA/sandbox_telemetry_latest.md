# sandbox_telemetry_parse — 2026-12-09 21:02:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3388944 lines=7504
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7488 |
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
| `chromeBrowserPssKb` | {'int': 7488} |
| `chromeGpuPssKb` | {'int': 7488} |
| `chromeOtherPssKb` | {'int': 7488} |
| `chromeProcesses` | {'int': 7488} |
| `chromeProfiles` | {'int': 7488} |
| `chromeRendererMaxPssKb` | {'int': 7488} |
| `chromeRendererPssKb` | {'int': 7488} |
| `chromeRenderers` | {'int': 7488} |
| `chromeTabs` | {'int': 7488} |
| `chromeTabsProbedProfiles` | {'int': 7488} |
| `chromeUtilityPssKb` | {'int': 7488} |
| `desktopPssKb` | {'int': 7488} |
| `hostPssKb` | {'int': 7488} |
| `kind` | {'str': 7488} |
| `memAvailableKb` | {'int': 7488} |
| `memTotalKb` | {'int': 7488} |
| `otherPssKb` | {'int': 7488} |
| `processes` | {'int': 7488} |
| `pssFallbackProcesses` | {'int': 7488} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
