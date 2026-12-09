# sandbox_telemetry_parse — 2026-12-09 08:11:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3135346 lines=6942
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6928 |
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
| `chromeBrowserPssKb` | {'int': 6928} |
| `chromeGpuPssKb` | {'int': 6928} |
| `chromeOtherPssKb` | {'int': 6928} |
| `chromeProcesses` | {'int': 6928} |
| `chromeProfiles` | {'int': 6928} |
| `chromeRendererMaxPssKb` | {'int': 6928} |
| `chromeRendererPssKb` | {'int': 6928} |
| `chromeRenderers` | {'int': 6928} |
| `chromeTabs` | {'int': 6928} |
| `chromeTabsProbedProfiles` | {'int': 6928} |
| `chromeUtilityPssKb` | {'int': 6928} |
| `desktopPssKb` | {'int': 6928} |
| `hostPssKb` | {'int': 6928} |
| `kind` | {'str': 6928} |
| `memAvailableKb` | {'int': 6928} |
| `memTotalKb` | {'int': 6928} |
| `otherPssKb` | {'int': 6928} |
| `processes` | {'int': 6928} |
| `pssFallbackProcesses` | {'int': 6928} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
