# sandbox_telemetry_parse — 2026-12-04 00:14:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=648054 lines=1441
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1431 |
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
| `chromeBrowserPssKb` | {'int': 1431} |
| `chromeGpuPssKb` | {'int': 1431} |
| `chromeOtherPssKb` | {'int': 1431} |
| `chromeProcesses` | {'int': 1431} |
| `chromeProfiles` | {'int': 1431} |
| `chromeRendererMaxPssKb` | {'int': 1431} |
| `chromeRendererPssKb` | {'int': 1431} |
| `chromeRenderers` | {'int': 1431} |
| `chromeTabs` | {'int': 1431} |
| `chromeTabsProbedProfiles` | {'int': 1431} |
| `chromeUtilityPssKb` | {'int': 1431} |
| `desktopPssKb` | {'int': 1431} |
| `hostPssKb` | {'int': 1431} |
| `kind` | {'str': 1431} |
| `memAvailableKb` | {'int': 1431} |
| `memTotalKb` | {'int': 1431} |
| `otherPssKb` | {'int': 1431} |
| `processes` | {'int': 1431} |
| `pssFallbackProcesses` | {'int': 1431} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
