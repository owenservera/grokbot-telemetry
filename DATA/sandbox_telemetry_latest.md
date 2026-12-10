# sandbox_telemetry_parse — 2026-12-10 11:36:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3689416 lines=8168
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8152 |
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
| `chromeBrowserPssKb` | {'int': 8152} |
| `chromeGpuPssKb` | {'int': 8152} |
| `chromeOtherPssKb` | {'int': 8152} |
| `chromeProcesses` | {'int': 8152} |
| `chromeProfiles` | {'int': 8152} |
| `chromeRendererMaxPssKb` | {'int': 8152} |
| `chromeRendererPssKb` | {'int': 8152} |
| `chromeRenderers` | {'int': 8152} |
| `chromeTabs` | {'int': 8152} |
| `chromeTabsProbedProfiles` | {'int': 8152} |
| `chromeUtilityPssKb` | {'int': 8152} |
| `desktopPssKb` | {'int': 8152} |
| `hostPssKb` | {'int': 8152} |
| `kind` | {'str': 8152} |
| `memAvailableKb` | {'int': 8152} |
| `memTotalKb` | {'int': 8152} |
| `otherPssKb` | {'int': 8152} |
| `processes` | {'int': 8152} |
| `pssFallbackProcesses` | {'int': 8152} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
