# sandbox_telemetry_parse — 2026-12-06 17:49:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1872448 lines=4150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4138 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 4138} |
| `chromeGpuPssKb` | {'int': 4138} |
| `chromeOtherPssKb` | {'int': 4138} |
| `chromeProcesses` | {'int': 4138} |
| `chromeProfiles` | {'int': 4138} |
| `chromeRendererMaxPssKb` | {'int': 4138} |
| `chromeRendererPssKb` | {'int': 4138} |
| `chromeRenderers` | {'int': 4138} |
| `chromeTabs` | {'int': 4138} |
| `chromeTabsProbedProfiles` | {'int': 4138} |
| `chromeUtilityPssKb` | {'int': 4138} |
| `desktopPssKb` | {'int': 4138} |
| `hostPssKb` | {'int': 4138} |
| `kind` | {'str': 4138} |
| `memAvailableKb` | {'int': 4138} |
| `memTotalKb` | {'int': 4138} |
| `otherPssKb` | {'int': 4138} |
| `processes` | {'int': 4138} |
| `pssFallbackProcesses` | {'int': 4138} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
