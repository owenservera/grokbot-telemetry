# sandbox_telemetry_parse — 2026-12-09 02:06:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3016875 lines=6680
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6666 |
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
| `chromeBrowserPssKb` | {'int': 6666} |
| `chromeGpuPssKb` | {'int': 6666} |
| `chromeOtherPssKb` | {'int': 6666} |
| `chromeProcesses` | {'int': 6666} |
| `chromeProfiles` | {'int': 6666} |
| `chromeRendererMaxPssKb` | {'int': 6666} |
| `chromeRendererPssKb` | {'int': 6666} |
| `chromeRenderers` | {'int': 6666} |
| `chromeTabs` | {'int': 6666} |
| `chromeTabsProbedProfiles` | {'int': 6666} |
| `chromeUtilityPssKb` | {'int': 6666} |
| `desktopPssKb` | {'int': 6666} |
| `hostPssKb` | {'int': 6666} |
| `kind` | {'str': 6666} |
| `memAvailableKb` | {'int': 6666} |
| `memTotalKb` | {'int': 6666} |
| `otherPssKb` | {'int': 6666} |
| `processes` | {'int': 6666} |
| `pssFallbackProcesses` | {'int': 6666} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
