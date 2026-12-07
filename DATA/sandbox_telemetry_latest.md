# sandbox_telemetry_parse — 2026-12-07 12:08:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2245938 lines=4975
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4963 |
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
| `chromeBrowserPssKb` | {'int': 4963} |
| `chromeGpuPssKb` | {'int': 4963} |
| `chromeOtherPssKb` | {'int': 4963} |
| `chromeProcesses` | {'int': 4963} |
| `chromeProfiles` | {'int': 4963} |
| `chromeRendererMaxPssKb` | {'int': 4963} |
| `chromeRendererPssKb` | {'int': 4963} |
| `chromeRenderers` | {'int': 4963} |
| `chromeTabs` | {'int': 4963} |
| `chromeTabsProbedProfiles` | {'int': 4963} |
| `chromeUtilityPssKb` | {'int': 4963} |
| `desktopPssKb` | {'int': 4963} |
| `hostPssKb` | {'int': 4963} |
| `kind` | {'str': 4963} |
| `memAvailableKb` | {'int': 4963} |
| `memTotalKb` | {'int': 4963} |
| `otherPssKb` | {'int': 4963} |
| `processes` | {'int': 4963} |
| `pssFallbackProcesses` | {'int': 4963} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
