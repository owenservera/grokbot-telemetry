# sandbox_telemetry_parse — 2026-11-29 02:35:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1173896 lines=2601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2593 |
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
| `chromeBrowserPssKb` | {'int': 2593} |
| `chromeGpuPssKb` | {'int': 2593} |
| `chromeOtherPssKb` | {'int': 2593} |
| `chromeProcesses` | {'int': 2593} |
| `chromeProfiles` | {'int': 2593} |
| `chromeRendererMaxPssKb` | {'int': 2593} |
| `chromeRendererPssKb` | {'int': 2593} |
| `chromeRenderers` | {'int': 2593} |
| `chromeTabs` | {'int': 2593} |
| `chromeTabsProbedProfiles` | {'int': 2593} |
| `chromeUtilityPssKb` | {'int': 2593} |
| `desktopPssKb` | {'int': 2593} |
| `hostPssKb` | {'int': 2593} |
| `kind` | {'str': 2593} |
| `memAvailableKb` | {'int': 2593} |
| `memTotalKb` | {'int': 2593} |
| `otherPssKb` | {'int': 2593} |
| `processes` | {'int': 2593} |
| `pssFallbackProcesses` | {'int': 2593} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
