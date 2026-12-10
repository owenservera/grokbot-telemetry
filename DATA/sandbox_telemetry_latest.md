# sandbox_telemetry_parse — 2026-12-10 13:11:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3721120 lines=8238
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8222 |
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
| `chromeBrowserPssKb` | {'int': 8222} |
| `chromeGpuPssKb` | {'int': 8222} |
| `chromeOtherPssKb` | {'int': 8222} |
| `chromeProcesses` | {'int': 8222} |
| `chromeProfiles` | {'int': 8222} |
| `chromeRendererMaxPssKb` | {'int': 8222} |
| `chromeRendererPssKb` | {'int': 8222} |
| `chromeRenderers` | {'int': 8222} |
| `chromeTabs` | {'int': 8222} |
| `chromeTabsProbedProfiles` | {'int': 8222} |
| `chromeUtilityPssKb` | {'int': 8222} |
| `desktopPssKb` | {'int': 8222} |
| `hostPssKb` | {'int': 8222} |
| `kind` | {'str': 8222} |
| `memAvailableKb` | {'int': 8222} |
| `memTotalKb` | {'int': 8222} |
| `otherPssKb` | {'int': 8222} |
| `processes` | {'int': 8222} |
| `pssFallbackProcesses` | {'int': 8222} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
