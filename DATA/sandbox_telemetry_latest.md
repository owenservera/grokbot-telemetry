# sandbox_telemetry_parse — 2026-12-09 03:27:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3044459 lines=6741
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6727 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6727} |
| `chromeGpuPssKb` | {'int': 6727} |
| `chromeOtherPssKb` | {'int': 6727} |
| `chromeProcesses` | {'int': 6727} |
| `chromeProfiles` | {'int': 6727} |
| `chromeRendererMaxPssKb` | {'int': 6727} |
| `chromeRendererPssKb` | {'int': 6727} |
| `chromeRenderers` | {'int': 6727} |
| `chromeTabs` | {'int': 6727} |
| `chromeTabsProbedProfiles` | {'int': 6727} |
| `chromeUtilityPssKb` | {'int': 6727} |
| `desktopPssKb` | {'int': 6727} |
| `hostPssKb` | {'int': 6727} |
| `kind` | {'str': 6727} |
| `memAvailableKb` | {'int': 6727} |
| `memTotalKb` | {'int': 6727} |
| `otherPssKb` | {'int': 6727} |
| `processes` | {'int': 6727} |
| `pssFallbackProcesses` | {'int': 6727} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
