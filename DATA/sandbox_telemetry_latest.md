# sandbox_telemetry_parse — 2026-12-06 06:11:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1649838 lines=3658
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3646 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3646} |
| `chromeGpuPssKb` | {'int': 3646} |
| `chromeOtherPssKb` | {'int': 3646} |
| `chromeProcesses` | {'int': 3646} |
| `chromeProfiles` | {'int': 3646} |
| `chromeRendererMaxPssKb` | {'int': 3646} |
| `chromeRendererPssKb` | {'int': 3646} |
| `chromeRenderers` | {'int': 3646} |
| `chromeTabs` | {'int': 3646} |
| `chromeTabsProbedProfiles` | {'int': 3646} |
| `chromeUtilityPssKb` | {'int': 3646} |
| `desktopPssKb` | {'int': 3646} |
| `hostPssKb` | {'int': 3646} |
| `kind` | {'str': 3646} |
| `memAvailableKb` | {'int': 3646} |
| `memTotalKb` | {'int': 3646} |
| `otherPssKb` | {'int': 3646} |
| `processes` | {'int': 3646} |
| `pssFallbackProcesses` | {'int': 3646} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
