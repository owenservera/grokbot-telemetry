# sandbox_telemetry_parse — 2026-12-01 09:25:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2251539 lines=4983
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4975 |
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
| `chromeBrowserPssKb` | {'int': 4975} |
| `chromeGpuPssKb` | {'int': 4975} |
| `chromeOtherPssKb` | {'int': 4975} |
| `chromeProcesses` | {'int': 4975} |
| `chromeProfiles` | {'int': 4975} |
| `chromeRendererMaxPssKb` | {'int': 4975} |
| `chromeRendererPssKb` | {'int': 4975} |
| `chromeRenderers` | {'int': 4975} |
| `chromeTabs` | {'int': 4975} |
| `chromeTabsProbedProfiles` | {'int': 4975} |
| `chromeUtilityPssKb` | {'int': 4975} |
| `desktopPssKb` | {'int': 4975} |
| `hostPssKb` | {'int': 4975} |
| `kind` | {'str': 4975} |
| `memAvailableKb` | {'int': 4975} |
| `memTotalKb` | {'int': 4975} |
| `otherPssKb` | {'int': 4975} |
| `processes` | {'int': 4975} |
| `pssFallbackProcesses` | {'int': 4975} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
