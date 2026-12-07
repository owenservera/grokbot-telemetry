# sandbox_telemetry_parse — 2026-12-07 16:33:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2334253 lines=5170
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5158 |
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
| `chromeBrowserPssKb` | {'int': 5158} |
| `chromeGpuPssKb` | {'int': 5158} |
| `chromeOtherPssKb` | {'int': 5158} |
| `chromeProcesses` | {'int': 5158} |
| `chromeProfiles` | {'int': 5158} |
| `chromeRendererMaxPssKb` | {'int': 5158} |
| `chromeRendererPssKb` | {'int': 5158} |
| `chromeRenderers` | {'int': 5158} |
| `chromeTabs` | {'int': 5158} |
| `chromeTabsProbedProfiles` | {'int': 5158} |
| `chromeUtilityPssKb` | {'int': 5158} |
| `desktopPssKb` | {'int': 5158} |
| `hostPssKb` | {'int': 5158} |
| `kind` | {'str': 5158} |
| `memAvailableKb` | {'int': 5158} |
| `memTotalKb` | {'int': 5158} |
| `otherPssKb` | {'int': 5158} |
| `processes` | {'int': 5158} |
| `pssFallbackProcesses` | {'int': 5158} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
