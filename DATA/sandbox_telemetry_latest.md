# sandbox_telemetry_parse — 2026-12-06 22:22:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1964288 lines=4353
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4341 |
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
| `chromeBrowserPssKb` | {'int': 4341} |
| `chromeGpuPssKb` | {'int': 4341} |
| `chromeOtherPssKb` | {'int': 4341} |
| `chromeProcesses` | {'int': 4341} |
| `chromeProfiles` | {'int': 4341} |
| `chromeRendererMaxPssKb` | {'int': 4341} |
| `chromeRendererPssKb` | {'int': 4341} |
| `chromeRenderers` | {'int': 4341} |
| `chromeTabs` | {'int': 4341} |
| `chromeTabsProbedProfiles` | {'int': 4341} |
| `chromeUtilityPssKb` | {'int': 4341} |
| `desktopPssKb` | {'int': 4341} |
| `hostPssKb` | {'int': 4341} |
| `kind` | {'str': 4341} |
| `memAvailableKb` | {'int': 4341} |
| `memTotalKb` | {'int': 4341} |
| `otherPssKb` | {'int': 4341} |
| `processes` | {'int': 4341} |
| `pssFallbackProcesses` | {'int': 4341} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
