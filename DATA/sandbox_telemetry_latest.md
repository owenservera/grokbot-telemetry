# sandbox_telemetry_parse — 2026-11-29 19:57:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1538177 lines=3406
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3398 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3398} |
| `chromeGpuPssKb` | {'int': 3398} |
| `chromeOtherPssKb` | {'int': 3398} |
| `chromeProcesses` | {'int': 3398} |
| `chromeProfiles` | {'int': 3398} |
| `chromeRendererMaxPssKb` | {'int': 3398} |
| `chromeRendererPssKb` | {'int': 3398} |
| `chromeRenderers` | {'int': 3398} |
| `chromeTabs` | {'int': 3398} |
| `chromeTabsProbedProfiles` | {'int': 3398} |
| `chromeUtilityPssKb` | {'int': 3398} |
| `desktopPssKb` | {'int': 3398} |
| `hostPssKb` | {'int': 3398} |
| `kind` | {'str': 3398} |
| `memAvailableKb` | {'int': 3398} |
| `memTotalKb` | {'int': 3398} |
| `otherPssKb` | {'int': 3398} |
| `processes` | {'int': 3398} |
| `pssFallbackProcesses` | {'int': 3398} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
