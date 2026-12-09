# sandbox_telemetry_parse — 2026-12-09 07:54:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3129465 lines=6929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6915 |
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
| `chromeBrowserPssKb` | {'int': 6915} |
| `chromeGpuPssKb` | {'int': 6915} |
| `chromeOtherPssKb` | {'int': 6915} |
| `chromeProcesses` | {'int': 6915} |
| `chromeProfiles` | {'int': 6915} |
| `chromeRendererMaxPssKb` | {'int': 6915} |
| `chromeRendererPssKb` | {'int': 6915} |
| `chromeRenderers` | {'int': 6915} |
| `chromeTabs` | {'int': 6915} |
| `chromeTabsProbedProfiles` | {'int': 6915} |
| `chromeUtilityPssKb` | {'int': 6915} |
| `desktopPssKb` | {'int': 6915} |
| `hostPssKb` | {'int': 6915} |
| `kind` | {'str': 6915} |
| `memAvailableKb` | {'int': 6915} |
| `memTotalKb` | {'int': 6915} |
| `otherPssKb` | {'int': 6915} |
| `processes` | {'int': 6915} |
| `pssFallbackProcesses` | {'int': 6915} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
