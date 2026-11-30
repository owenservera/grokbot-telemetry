# sandbox_telemetry_parse — 2026-11-30 17:50:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1970270 lines=4361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4353 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4353} |
| `chromeGpuPssKb` | {'int': 4353} |
| `chromeOtherPssKb` | {'int': 4353} |
| `chromeProcesses` | {'int': 4353} |
| `chromeProfiles` | {'int': 4353} |
| `chromeRendererMaxPssKb` | {'int': 4353} |
| `chromeRendererPssKb` | {'int': 4353} |
| `chromeRenderers` | {'int': 4353} |
| `chromeTabs` | {'int': 4353} |
| `chromeTabsProbedProfiles` | {'int': 4353} |
| `chromeUtilityPssKb` | {'int': 4353} |
| `desktopPssKb` | {'int': 4353} |
| `hostPssKb` | {'int': 4353} |
| `kind` | {'str': 4353} |
| `memAvailableKb` | {'int': 4353} |
| `memTotalKb` | {'int': 4353} |
| `otherPssKb` | {'int': 4353} |
| `processes` | {'int': 4353} |
| `pssFallbackProcesses` | {'int': 4353} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
