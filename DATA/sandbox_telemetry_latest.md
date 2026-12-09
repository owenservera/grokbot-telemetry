# sandbox_telemetry_parse — 2026-12-09 15:54:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3290044 lines=7284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7270 |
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
| `chromeBrowserPssKb` | {'int': 7270} |
| `chromeGpuPssKb` | {'int': 7270} |
| `chromeOtherPssKb` | {'int': 7270} |
| `chromeProcesses` | {'int': 7270} |
| `chromeProfiles` | {'int': 7270} |
| `chromeRendererMaxPssKb` | {'int': 7270} |
| `chromeRendererPssKb` | {'int': 7270} |
| `chromeRenderers` | {'int': 7270} |
| `chromeTabs` | {'int': 7270} |
| `chromeTabsProbedProfiles` | {'int': 7270} |
| `chromeUtilityPssKb` | {'int': 7270} |
| `desktopPssKb` | {'int': 7270} |
| `hostPssKb` | {'int': 7270} |
| `kind` | {'str': 7270} |
| `memAvailableKb` | {'int': 7270} |
| `memTotalKb` | {'int': 7270} |
| `otherPssKb` | {'int': 7270} |
| `processes` | {'int': 7270} |
| `pssFallbackProcesses` | {'int': 7270} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
