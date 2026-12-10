# sandbox_telemetry_parse — 2026-12-10 11:02:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3676733 lines=8140
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8124 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8124} |
| `chromeGpuPssKb` | {'int': 8124} |
| `chromeOtherPssKb` | {'int': 8124} |
| `chromeProcesses` | {'int': 8124} |
| `chromeProfiles` | {'int': 8124} |
| `chromeRendererMaxPssKb` | {'int': 8124} |
| `chromeRendererPssKb` | {'int': 8124} |
| `chromeRenderers` | {'int': 8124} |
| `chromeTabs` | {'int': 8124} |
| `chromeTabsProbedProfiles` | {'int': 8124} |
| `chromeUtilityPssKb` | {'int': 8124} |
| `desktopPssKb` | {'int': 8124} |
| `hostPssKb` | {'int': 8124} |
| `kind` | {'str': 8124} |
| `memAvailableKb` | {'int': 8124} |
| `memTotalKb` | {'int': 8124} |
| `otherPssKb` | {'int': 8124} |
| `processes` | {'int': 8124} |
| `pssFallbackProcesses` | {'int': 8124} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
