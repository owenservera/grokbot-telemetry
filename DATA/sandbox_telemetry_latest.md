# sandbox_telemetry_parse — 2026-12-10 23:35:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3933225 lines=8708
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8690 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8690} |
| `chromeGpuPssKb` | {'int': 8690} |
| `chromeOtherPssKb` | {'int': 8690} |
| `chromeProcesses` | {'int': 8690} |
| `chromeProfiles` | {'int': 8690} |
| `chromeRendererMaxPssKb` | {'int': 8690} |
| `chromeRendererPssKb` | {'int': 8690} |
| `chromeRenderers` | {'int': 8690} |
| `chromeTabs` | {'int': 8690} |
| `chromeTabsProbedProfiles` | {'int': 8690} |
| `chromeUtilityPssKb` | {'int': 8690} |
| `desktopPssKb` | {'int': 8690} |
| `hostPssKb` | {'int': 8690} |
| `kind` | {'str': 8690} |
| `memAvailableKb` | {'int': 8690} |
| `memTotalKb` | {'int': 8690} |
| `otherPssKb` | {'int': 8690} |
| `processes` | {'int': 8690} |
| `pssFallbackProcesses` | {'int': 8690} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
