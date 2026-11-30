# sandbox_telemetry_parse — 2026-11-30 20:20:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2015961 lines=4462
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4454 |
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
| `chromeBrowserPssKb` | {'int': 4454} |
| `chromeGpuPssKb` | {'int': 4454} |
| `chromeOtherPssKb` | {'int': 4454} |
| `chromeProcesses` | {'int': 4454} |
| `chromeProfiles` | {'int': 4454} |
| `chromeRendererMaxPssKb` | {'int': 4454} |
| `chromeRendererPssKb` | {'int': 4454} |
| `chromeRenderers` | {'int': 4454} |
| `chromeTabs` | {'int': 4454} |
| `chromeTabsProbedProfiles` | {'int': 4454} |
| `chromeUtilityPssKb` | {'int': 4454} |
| `desktopPssKb` | {'int': 4454} |
| `hostPssKb` | {'int': 4454} |
| `kind` | {'str': 4454} |
| `memAvailableKb` | {'int': 4454} |
| `memTotalKb` | {'int': 4454} |
| `otherPssKb` | {'int': 4454} |
| `processes` | {'int': 4454} |
| `pssFallbackProcesses` | {'int': 4454} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
