# sandbox_telemetry_parse — 2026-12-10 06:17:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3580717 lines=7928
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7912 |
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
| `chromeBrowserPssKb` | {'int': 7912} |
| `chromeGpuPssKb` | {'int': 7912} |
| `chromeOtherPssKb` | {'int': 7912} |
| `chromeProcesses` | {'int': 7912} |
| `chromeProfiles` | {'int': 7912} |
| `chromeRendererMaxPssKb` | {'int': 7912} |
| `chromeRendererPssKb` | {'int': 7912} |
| `chromeRenderers` | {'int': 7912} |
| `chromeTabs` | {'int': 7912} |
| `chromeTabsProbedProfiles` | {'int': 7912} |
| `chromeUtilityPssKb` | {'int': 7912} |
| `desktopPssKb` | {'int': 7912} |
| `hostPssKb` | {'int': 7912} |
| `kind` | {'str': 7912} |
| `memAvailableKb` | {'int': 7912} |
| `memTotalKb` | {'int': 7912} |
| `otherPssKb` | {'int': 7912} |
| `processes` | {'int': 7912} |
| `pssFallbackProcesses` | {'int': 7912} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
