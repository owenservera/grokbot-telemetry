# sandbox_telemetry_parse — 2026-12-11 00:17:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3947720 lines=8740
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8722 |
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
| `chromeBrowserPssKb` | {'int': 8722} |
| `chromeGpuPssKb` | {'int': 8722} |
| `chromeOtherPssKb` | {'int': 8722} |
| `chromeProcesses` | {'int': 8722} |
| `chromeProfiles` | {'int': 8722} |
| `chromeRendererMaxPssKb` | {'int': 8722} |
| `chromeRendererPssKb` | {'int': 8722} |
| `chromeRenderers` | {'int': 8722} |
| `chromeTabs` | {'int': 8722} |
| `chromeTabsProbedProfiles` | {'int': 8722} |
| `chromeUtilityPssKb` | {'int': 8722} |
| `desktopPssKb` | {'int': 8722} |
| `hostPssKb` | {'int': 8722} |
| `kind` | {'str': 8722} |
| `memAvailableKb` | {'int': 8722} |
| `memTotalKb` | {'int': 8722} |
| `otherPssKb` | {'int': 8722} |
| `processes` | {'int': 8722} |
| `pssFallbackProcesses` | {'int': 8722} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
