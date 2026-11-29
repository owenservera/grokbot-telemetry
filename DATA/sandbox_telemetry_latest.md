# sandbox_telemetry_parse — 2026-11-30 00:23:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1626425 lines=3601
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3593 |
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
| `chromeBrowserPssKb` | {'int': 3593} |
| `chromeGpuPssKb` | {'int': 3593} |
| `chromeOtherPssKb` | {'int': 3593} |
| `chromeProcesses` | {'int': 3593} |
| `chromeProfiles` | {'int': 3593} |
| `chromeRendererMaxPssKb` | {'int': 3593} |
| `chromeRendererPssKb` | {'int': 3593} |
| `chromeRenderers` | {'int': 3593} |
| `chromeTabs` | {'int': 3593} |
| `chromeTabsProbedProfiles` | {'int': 3593} |
| `chromeUtilityPssKb` | {'int': 3593} |
| `desktopPssKb` | {'int': 3593} |
| `hostPssKb` | {'int': 3593} |
| `kind` | {'str': 3593} |
| `memAvailableKb` | {'int': 3593} |
| `memTotalKb` | {'int': 3593} |
| `otherPssKb` | {'int': 3593} |
| `processes` | {'int': 3593} |
| `pssFallbackProcesses` | {'int': 3593} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
