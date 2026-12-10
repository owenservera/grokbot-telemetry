# sandbox_telemetry_parse — 2026-12-10 13:25:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3724744 lines=8246
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8230 |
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
| `chromeBrowserPssKb` | {'int': 8230} |
| `chromeGpuPssKb` | {'int': 8230} |
| `chromeOtherPssKb` | {'int': 8230} |
| `chromeProcesses` | {'int': 8230} |
| `chromeProfiles` | {'int': 8230} |
| `chromeRendererMaxPssKb` | {'int': 8230} |
| `chromeRendererPssKb` | {'int': 8230} |
| `chromeRenderers` | {'int': 8230} |
| `chromeTabs` | {'int': 8230} |
| `chromeTabsProbedProfiles` | {'int': 8230} |
| `chromeUtilityPssKb` | {'int': 8230} |
| `desktopPssKb` | {'int': 8230} |
| `hostPssKb` | {'int': 8230} |
| `kind` | {'str': 8230} |
| `memAvailableKb` | {'int': 8230} |
| `memTotalKb` | {'int': 8230} |
| `otherPssKb` | {'int': 8230} |
| `processes` | {'int': 8230} |
| `pssFallbackProcesses` | {'int': 8230} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
