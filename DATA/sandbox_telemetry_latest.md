# sandbox_telemetry_parse — 2026-12-04 23:32:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1099513 lines=2441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2429 |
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
| `chromeBrowserPssKb` | {'int': 2429} |
| `chromeGpuPssKb` | {'int': 2429} |
| `chromeOtherPssKb` | {'int': 2429} |
| `chromeProcesses` | {'int': 2429} |
| `chromeProfiles` | {'int': 2429} |
| `chromeRendererMaxPssKb` | {'int': 2429} |
| `chromeRendererPssKb` | {'int': 2429} |
| `chromeRenderers` | {'int': 2429} |
| `chromeTabs` | {'int': 2429} |
| `chromeTabsProbedProfiles` | {'int': 2429} |
| `chromeUtilityPssKb` | {'int': 2429} |
| `desktopPssKb` | {'int': 2429} |
| `hostPssKb` | {'int': 2429} |
| `kind` | {'str': 2429} |
| `memAvailableKb` | {'int': 2429} |
| `memTotalKb` | {'int': 2429} |
| `otherPssKb` | {'int': 2429} |
| `processes` | {'int': 2429} |
| `pssFallbackProcesses` | {'int': 2429} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
