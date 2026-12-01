# sandbox_telemetry_parse — 2026-12-01 01:20:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2105480 lines=4660
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4652 |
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
| `chromeBrowserPssKb` | {'int': 4652} |
| `chromeGpuPssKb` | {'int': 4652} |
| `chromeOtherPssKb` | {'int': 4652} |
| `chromeProcesses` | {'int': 4652} |
| `chromeProfiles` | {'int': 4652} |
| `chromeRendererMaxPssKb` | {'int': 4652} |
| `chromeRendererPssKb` | {'int': 4652} |
| `chromeRenderers` | {'int': 4652} |
| `chromeTabs` | {'int': 4652} |
| `chromeTabsProbedProfiles` | {'int': 4652} |
| `chromeUtilityPssKb` | {'int': 4652} |
| `desktopPssKb` | {'int': 4652} |
| `hostPssKb` | {'int': 4652} |
| `kind` | {'str': 4652} |
| `memAvailableKb` | {'int': 4652} |
| `memTotalKb` | {'int': 4652} |
| `otherPssKb` | {'int': 4652} |
| `processes` | {'int': 4652} |
| `pssFallbackProcesses` | {'int': 4652} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
