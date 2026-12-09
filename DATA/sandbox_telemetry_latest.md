# sandbox_telemetry_parse — 2026-12-09 07:32:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3122231 lines=6913
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6899 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6899} |
| `chromeGpuPssKb` | {'int': 6899} |
| `chromeOtherPssKb` | {'int': 6899} |
| `chromeProcesses` | {'int': 6899} |
| `chromeProfiles` | {'int': 6899} |
| `chromeRendererMaxPssKb` | {'int': 6899} |
| `chromeRendererPssKb` | {'int': 6899} |
| `chromeRenderers` | {'int': 6899} |
| `chromeTabs` | {'int': 6899} |
| `chromeTabsProbedProfiles` | {'int': 6899} |
| `chromeUtilityPssKb` | {'int': 6899} |
| `desktopPssKb` | {'int': 6899} |
| `hostPssKb` | {'int': 6899} |
| `kind` | {'str': 6899} |
| `memAvailableKb` | {'int': 6899} |
| `memTotalKb` | {'int': 6899} |
| `otherPssKb` | {'int': 6899} |
| `processes` | {'int': 6899} |
| `pssFallbackProcesses` | {'int': 6899} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
