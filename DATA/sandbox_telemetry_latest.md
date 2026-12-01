# sandbox_telemetry_parse — 2026-12-01 20:02:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2450232 lines=5424
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5414 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5414} |
| `chromeGpuPssKb` | {'int': 5414} |
| `chromeOtherPssKb` | {'int': 5414} |
| `chromeProcesses` | {'int': 5414} |
| `chromeProfiles` | {'int': 5414} |
| `chromeRendererMaxPssKb` | {'int': 5414} |
| `chromeRendererPssKb` | {'int': 5414} |
| `chromeRenderers` | {'int': 5414} |
| `chromeTabs` | {'int': 5414} |
| `chromeTabsProbedProfiles` | {'int': 5414} |
| `chromeUtilityPssKb` | {'int': 5414} |
| `desktopPssKb` | {'int': 5414} |
| `hostPssKb` | {'int': 5414} |
| `kind` | {'str': 5414} |
| `memAvailableKb` | {'int': 5414} |
| `memTotalKb` | {'int': 5414} |
| `otherPssKb` | {'int': 5414} |
| `processes` | {'int': 5414} |
| `pssFallbackProcesses` | {'int': 5414} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
