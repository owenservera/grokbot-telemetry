# sandbox_telemetry_parse — 2026-12-03 01:38:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=209777 lines=472
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 462 |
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
| `chromeBrowserPssKb` | {'int': 462} |
| `chromeGpuPssKb` | {'int': 462} |
| `chromeOtherPssKb` | {'int': 462} |
| `chromeProcesses` | {'int': 462} |
| `chromeProfiles` | {'int': 462} |
| `chromeRendererMaxPssKb` | {'int': 462} |
| `chromeRendererPssKb` | {'int': 462} |
| `chromeRenderers` | {'int': 462} |
| `chromeTabs` | {'int': 462} |
| `chromeTabsProbedProfiles` | {'int': 462} |
| `chromeUtilityPssKb` | {'int': 462} |
| `desktopPssKb` | {'int': 462} |
| `hostPssKb` | {'int': 462} |
| `kind` | {'str': 462} |
| `memAvailableKb` | {'int': 462} |
| `memTotalKb` | {'int': 462} |
| `otherPssKb` | {'int': 462} |
| `processes` | {'int': 462} |
| `pssFallbackProcesses` | {'int': 462} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
