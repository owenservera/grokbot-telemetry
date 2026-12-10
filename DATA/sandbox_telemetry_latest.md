# sandbox_telemetry_parse — 2026-12-10 21:17:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3889747 lines=8612
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8594 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8594} |
| `chromeGpuPssKb` | {'int': 8594} |
| `chromeOtherPssKb` | {'int': 8594} |
| `chromeProcesses` | {'int': 8594} |
| `chromeProfiles` | {'int': 8594} |
| `chromeRendererMaxPssKb` | {'int': 8594} |
| `chromeRendererPssKb` | {'int': 8594} |
| `chromeRenderers` | {'int': 8594} |
| `chromeTabs` | {'int': 8594} |
| `chromeTabsProbedProfiles` | {'int': 8594} |
| `chromeUtilityPssKb` | {'int': 8594} |
| `desktopPssKb` | {'int': 8594} |
| `hostPssKb` | {'int': 8594} |
| `kind` | {'str': 8594} |
| `memAvailableKb` | {'int': 8594} |
| `memTotalKb` | {'int': 8594} |
| `otherPssKb` | {'int': 8594} |
| `processes` | {'int': 8594} |
| `pssFallbackProcesses` | {'int': 8594} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
