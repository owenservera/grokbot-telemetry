# sandbox_telemetry_parse — 2026-12-09 13:00:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3231667 lines=7155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7141 |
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
| `chromeBrowserPssKb` | {'int': 7141} |
| `chromeGpuPssKb` | {'int': 7141} |
| `chromeOtherPssKb` | {'int': 7141} |
| `chromeProcesses` | {'int': 7141} |
| `chromeProfiles` | {'int': 7141} |
| `chromeRendererMaxPssKb` | {'int': 7141} |
| `chromeRendererPssKb` | {'int': 7141} |
| `chromeRenderers` | {'int': 7141} |
| `chromeTabs` | {'int': 7141} |
| `chromeTabsProbedProfiles` | {'int': 7141} |
| `chromeUtilityPssKb` | {'int': 7141} |
| `desktopPssKb` | {'int': 7141} |
| `hostPssKb` | {'int': 7141} |
| `kind` | {'str': 7141} |
| `memAvailableKb` | {'int': 7141} |
| `memTotalKb` | {'int': 7141} |
| `otherPssKb` | {'int': 7141} |
| `processes` | {'int': 7141} |
| `pssFallbackProcesses` | {'int': 7141} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
