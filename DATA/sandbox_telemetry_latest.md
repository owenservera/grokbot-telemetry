# sandbox_telemetry_parse — 2026-12-09 14:53:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3267849 lines=7235
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7221 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7221} |
| `chromeGpuPssKb` | {'int': 7221} |
| `chromeOtherPssKb` | {'int': 7221} |
| `chromeProcesses` | {'int': 7221} |
| `chromeProfiles` | {'int': 7221} |
| `chromeRendererMaxPssKb` | {'int': 7221} |
| `chromeRendererPssKb` | {'int': 7221} |
| `chromeRenderers` | {'int': 7221} |
| `chromeTabs` | {'int': 7221} |
| `chromeTabsProbedProfiles` | {'int': 7221} |
| `chromeUtilityPssKb` | {'int': 7221} |
| `desktopPssKb` | {'int': 7221} |
| `hostPssKb` | {'int': 7221} |
| `kind` | {'str': 7221} |
| `memAvailableKb` | {'int': 7221} |
| `memTotalKb` | {'int': 7221} |
| `otherPssKb` | {'int': 7221} |
| `processes` | {'int': 7221} |
| `pssFallbackProcesses` | {'int': 7221} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
