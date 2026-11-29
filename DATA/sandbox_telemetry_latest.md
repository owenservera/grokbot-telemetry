# sandbox_telemetry_parse — 2026-11-29 19:19:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1525505 lines=3378
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3370 |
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
| `chromeBrowserPssKb` | {'int': 3370} |
| `chromeGpuPssKb` | {'int': 3370} |
| `chromeOtherPssKb` | {'int': 3370} |
| `chromeProcesses` | {'int': 3370} |
| `chromeProfiles` | {'int': 3370} |
| `chromeRendererMaxPssKb` | {'int': 3370} |
| `chromeRendererPssKb` | {'int': 3370} |
| `chromeRenderers` | {'int': 3370} |
| `chromeTabs` | {'int': 3370} |
| `chromeTabsProbedProfiles` | {'int': 3370} |
| `chromeUtilityPssKb` | {'int': 3370} |
| `desktopPssKb` | {'int': 3370} |
| `hostPssKb` | {'int': 3370} |
| `kind` | {'str': 3370} |
| `memAvailableKb` | {'int': 3370} |
| `memTotalKb` | {'int': 3370} |
| `otherPssKb` | {'int': 3370} |
| `processes` | {'int': 3370} |
| `pssFallbackProcesses` | {'int': 3370} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
