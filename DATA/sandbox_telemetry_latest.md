# sandbox_telemetry_parse — 2026-12-08 15:42:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2815840 lines=6234
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6222 |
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
| `chromeBrowserPssKb` | {'int': 6222} |
| `chromeGpuPssKb` | {'int': 6222} |
| `chromeOtherPssKb` | {'int': 6222} |
| `chromeProcesses` | {'int': 6222} |
| `chromeProfiles` | {'int': 6222} |
| `chromeRendererMaxPssKb` | {'int': 6222} |
| `chromeRendererPssKb` | {'int': 6222} |
| `chromeRenderers` | {'int': 6222} |
| `chromeTabs` | {'int': 6222} |
| `chromeTabsProbedProfiles` | {'int': 6222} |
| `chromeUtilityPssKb` | {'int': 6222} |
| `desktopPssKb` | {'int': 6222} |
| `hostPssKb` | {'int': 6222} |
| `kind` | {'str': 6222} |
| `memAvailableKb` | {'int': 6222} |
| `memTotalKb` | {'int': 6222} |
| `otherPssKb` | {'int': 6222} |
| `processes` | {'int': 6222} |
| `pssFallbackProcesses` | {'int': 6222} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
