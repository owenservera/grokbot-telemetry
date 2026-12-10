# sandbox_telemetry_parse — 2026-12-10 16:10:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3781359 lines=8371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8355 |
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
| `chromeBrowserPssKb` | {'int': 8355} |
| `chromeGpuPssKb` | {'int': 8355} |
| `chromeOtherPssKb` | {'int': 8355} |
| `chromeProcesses` | {'int': 8355} |
| `chromeProfiles` | {'int': 8355} |
| `chromeRendererMaxPssKb` | {'int': 8355} |
| `chromeRendererPssKb` | {'int': 8355} |
| `chromeRenderers` | {'int': 8355} |
| `chromeTabs` | {'int': 8355} |
| `chromeTabsProbedProfiles` | {'int': 8355} |
| `chromeUtilityPssKb` | {'int': 8355} |
| `desktopPssKb` | {'int': 8355} |
| `hostPssKb` | {'int': 8355} |
| `kind` | {'str': 8355} |
| `memAvailableKb` | {'int': 8355} |
| `memTotalKb` | {'int': 8355} |
| `otherPssKb` | {'int': 8355} |
| `processes` | {'int': 8355} |
| `pssFallbackProcesses` | {'int': 8355} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
