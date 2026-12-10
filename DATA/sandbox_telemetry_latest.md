# sandbox_telemetry_parse — 2026-12-10 01:30:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3476245 lines=7697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7681 |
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
| `chromeBrowserPssKb` | {'int': 7681} |
| `chromeGpuPssKb` | {'int': 7681} |
| `chromeOtherPssKb` | {'int': 7681} |
| `chromeProcesses` | {'int': 7681} |
| `chromeProfiles` | {'int': 7681} |
| `chromeRendererMaxPssKb` | {'int': 7681} |
| `chromeRendererPssKb` | {'int': 7681} |
| `chromeRenderers` | {'int': 7681} |
| `chromeTabs` | {'int': 7681} |
| `chromeTabsProbedProfiles` | {'int': 7681} |
| `chromeUtilityPssKb` | {'int': 7681} |
| `desktopPssKb` | {'int': 7681} |
| `hostPssKb` | {'int': 7681} |
| `kind` | {'str': 7681} |
| `memAvailableKb` | {'int': 7681} |
| `memTotalKb` | {'int': 7681} |
| `otherPssKb` | {'int': 7681} |
| `processes` | {'int': 7681} |
| `pssFallbackProcesses` | {'int': 7681} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
