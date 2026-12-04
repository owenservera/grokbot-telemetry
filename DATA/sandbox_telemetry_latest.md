# sandbox_telemetry_parse — 2026-12-04 05:29:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=749356 lines=1665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1655 |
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
| `chromeBrowserPssKb` | {'int': 1655} |
| `chromeGpuPssKb` | {'int': 1655} |
| `chromeOtherPssKb` | {'int': 1655} |
| `chromeProcesses` | {'int': 1655} |
| `chromeProfiles` | {'int': 1655} |
| `chromeRendererMaxPssKb` | {'int': 1655} |
| `chromeRendererPssKb` | {'int': 1655} |
| `chromeRenderers` | {'int': 1655} |
| `chromeTabs` | {'int': 1655} |
| `chromeTabsProbedProfiles` | {'int': 1655} |
| `chromeUtilityPssKb` | {'int': 1655} |
| `desktopPssKb` | {'int': 1655} |
| `hostPssKb` | {'int': 1655} |
| `kind` | {'str': 1655} |
| `memAvailableKb` | {'int': 1655} |
| `memTotalKb` | {'int': 1655} |
| `otherPssKb` | {'int': 1655} |
| `processes` | {'int': 1655} |
| `pssFallbackProcesses` | {'int': 1655} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
