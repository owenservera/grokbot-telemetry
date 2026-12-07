# sandbox_telemetry_parse — 2026-12-07 09:46:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2191137 lines=4854
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4842 |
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
| `chromeBrowserPssKb` | {'int': 4842} |
| `chromeGpuPssKb` | {'int': 4842} |
| `chromeOtherPssKb` | {'int': 4842} |
| `chromeProcesses` | {'int': 4842} |
| `chromeProfiles` | {'int': 4842} |
| `chromeRendererMaxPssKb` | {'int': 4842} |
| `chromeRendererPssKb` | {'int': 4842} |
| `chromeRenderers` | {'int': 4842} |
| `chromeTabs` | {'int': 4842} |
| `chromeTabsProbedProfiles` | {'int': 4842} |
| `chromeUtilityPssKb` | {'int': 4842} |
| `desktopPssKb` | {'int': 4842} |
| `hostPssKb` | {'int': 4842} |
| `kind` | {'str': 4842} |
| `memAvailableKb` | {'int': 4842} |
| `memTotalKb` | {'int': 4842} |
| `otherPssKb` | {'int': 4842} |
| `processes` | {'int': 4842} |
| `pssFallbackProcesses` | {'int': 4842} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
