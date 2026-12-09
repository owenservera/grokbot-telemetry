# sandbox_telemetry_parse — 2026-12-09 03:56:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3050787 lines=6755
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6741 |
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
| `chromeBrowserPssKb` | {'int': 6741} |
| `chromeGpuPssKb` | {'int': 6741} |
| `chromeOtherPssKb` | {'int': 6741} |
| `chromeProcesses` | {'int': 6741} |
| `chromeProfiles` | {'int': 6741} |
| `chromeRendererMaxPssKb` | {'int': 6741} |
| `chromeRendererPssKb` | {'int': 6741} |
| `chromeRenderers` | {'int': 6741} |
| `chromeTabs` | {'int': 6741} |
| `chromeTabsProbedProfiles` | {'int': 6741} |
| `chromeUtilityPssKb` | {'int': 6741} |
| `desktopPssKb` | {'int': 6741} |
| `hostPssKb` | {'int': 6741} |
| `kind` | {'str': 6741} |
| `memAvailableKb` | {'int': 6741} |
| `memTotalKb` | {'int': 6741} |
| `otherPssKb` | {'int': 6741} |
| `processes` | {'int': 6741} |
| `pssFallbackProcesses` | {'int': 6741} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
