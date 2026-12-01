# sandbox_telemetry_parse — 2026-12-01 10:11:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2267368 lines=5018
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5010 |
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
| `chromeBrowserPssKb` | {'int': 5010} |
| `chromeGpuPssKb` | {'int': 5010} |
| `chromeOtherPssKb` | {'int': 5010} |
| `chromeProcesses` | {'int': 5010} |
| `chromeProfiles` | {'int': 5010} |
| `chromeRendererMaxPssKb` | {'int': 5010} |
| `chromeRendererPssKb` | {'int': 5010} |
| `chromeRenderers` | {'int': 5010} |
| `chromeTabs` | {'int': 5010} |
| `chromeTabsProbedProfiles` | {'int': 5010} |
| `chromeUtilityPssKb` | {'int': 5010} |
| `desktopPssKb` | {'int': 5010} |
| `hostPssKb` | {'int': 5010} |
| `kind` | {'str': 5010} |
| `memAvailableKb` | {'int': 5010} |
| `memTotalKb` | {'int': 5010} |
| `otherPssKb` | {'int': 5010} |
| `processes` | {'int': 5010} |
| `pssFallbackProcesses` | {'int': 5010} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
