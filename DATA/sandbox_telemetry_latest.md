# sandbox_telemetry_parse — 2026-12-02 11:55:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2757266 lines=6103
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6093 |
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
| `chromeBrowserPssKb` | {'int': 6093} |
| `chromeGpuPssKb` | {'int': 6093} |
| `chromeOtherPssKb` | {'int': 6093} |
| `chromeProcesses` | {'int': 6093} |
| `chromeProfiles` | {'int': 6093} |
| `chromeRendererMaxPssKb` | {'int': 6093} |
| `chromeRendererPssKb` | {'int': 6093} |
| `chromeRenderers` | {'int': 6093} |
| `chromeTabs` | {'int': 6093} |
| `chromeTabsProbedProfiles` | {'int': 6093} |
| `chromeUtilityPssKb` | {'int': 6093} |
| `desktopPssKb` | {'int': 6093} |
| `hostPssKb` | {'int': 6093} |
| `kind` | {'str': 6093} |
| `memAvailableKb` | {'int': 6093} |
| `memTotalKb` | {'int': 6093} |
| `otherPssKb` | {'int': 6093} |
| `processes` | {'int': 6093} |
| `pssFallbackProcesses` | {'int': 6093} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
