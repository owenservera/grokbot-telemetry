# sandbox_telemetry_parse — 2026-12-03 13:09:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=431378 lines=962
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 952 |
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
| `chromeBrowserPssKb` | {'int': 952} |
| `chromeGpuPssKb` | {'int': 952} |
| `chromeOtherPssKb` | {'int': 952} |
| `chromeProcesses` | {'int': 952} |
| `chromeProfiles` | {'int': 952} |
| `chromeRendererMaxPssKb` | {'int': 952} |
| `chromeRendererPssKb` | {'int': 952} |
| `chromeRenderers` | {'int': 952} |
| `chromeTabs` | {'int': 952} |
| `chromeTabsProbedProfiles` | {'int': 952} |
| `chromeUtilityPssKb` | {'int': 952} |
| `desktopPssKb` | {'int': 952} |
| `hostPssKb` | {'int': 952} |
| `kind` | {'str': 952} |
| `memAvailableKb` | {'int': 952} |
| `memTotalKb` | {'int': 952} |
| `otherPssKb` | {'int': 952} |
| `processes` | {'int': 952} |
| `pssFallbackProcesses` | {'int': 952} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
