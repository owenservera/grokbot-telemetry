# sandbox_telemetry_parse — 2026-12-01 12:59:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2324791 lines=5145
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5137 |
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
| `chromeBrowserPssKb` | {'int': 5137} |
| `chromeGpuPssKb` | {'int': 5137} |
| `chromeOtherPssKb` | {'int': 5137} |
| `chromeProcesses` | {'int': 5137} |
| `chromeProfiles` | {'int': 5137} |
| `chromeRendererMaxPssKb` | {'int': 5137} |
| `chromeRendererPssKb` | {'int': 5137} |
| `chromeRenderers` | {'int': 5137} |
| `chromeTabs` | {'int': 5137} |
| `chromeTabsProbedProfiles` | {'int': 5137} |
| `chromeUtilityPssKb` | {'int': 5137} |
| `desktopPssKb` | {'int': 5137} |
| `hostPssKb` | {'int': 5137} |
| `kind` | {'str': 5137} |
| `memAvailableKb` | {'int': 5137} |
| `memTotalKb` | {'int': 5137} |
| `otherPssKb` | {'int': 5137} |
| `processes` | {'int': 5137} |
| `pssFallbackProcesses` | {'int': 5137} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
