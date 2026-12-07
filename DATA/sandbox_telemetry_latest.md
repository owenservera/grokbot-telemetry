# sandbox_telemetry_parse — 2026-12-07 12:09:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2246843 lines=4977
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4965 |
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
| `chromeBrowserPssKb` | {'int': 4965} |
| `chromeGpuPssKb` | {'int': 4965} |
| `chromeOtherPssKb` | {'int': 4965} |
| `chromeProcesses` | {'int': 4965} |
| `chromeProfiles` | {'int': 4965} |
| `chromeRendererMaxPssKb` | {'int': 4965} |
| `chromeRendererPssKb` | {'int': 4965} |
| `chromeRenderers` | {'int': 4965} |
| `chromeTabs` | {'int': 4965} |
| `chromeTabsProbedProfiles` | {'int': 4965} |
| `chromeUtilityPssKb` | {'int': 4965} |
| `desktopPssKb` | {'int': 4965} |
| `hostPssKb` | {'int': 4965} |
| `kind` | {'str': 4965} |
| `memAvailableKb` | {'int': 4965} |
| `memTotalKb` | {'int': 4965} |
| `otherPssKb` | {'int': 4965} |
| `processes` | {'int': 4965} |
| `pssFallbackProcesses` | {'int': 4965} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
