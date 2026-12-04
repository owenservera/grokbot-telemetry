# sandbox_telemetry_parse — 2026-12-04 12:13:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=873847 lines=1942
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1930 |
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
| `chromeBrowserPssKb` | {'int': 1930} |
| `chromeGpuPssKb` | {'int': 1930} |
| `chromeOtherPssKb` | {'int': 1930} |
| `chromeProcesses` | {'int': 1930} |
| `chromeProfiles` | {'int': 1930} |
| `chromeRendererMaxPssKb` | {'int': 1930} |
| `chromeRendererPssKb` | {'int': 1930} |
| `chromeRenderers` | {'int': 1930} |
| `chromeTabs` | {'int': 1930} |
| `chromeTabsProbedProfiles` | {'int': 1930} |
| `chromeUtilityPssKb` | {'int': 1930} |
| `desktopPssKb` | {'int': 1930} |
| `hostPssKb` | {'int': 1930} |
| `kind` | {'str': 1930} |
| `memAvailableKb` | {'int': 1930} |
| `memTotalKb` | {'int': 1930} |
| `otherPssKb` | {'int': 1930} |
| `processes` | {'int': 1930} |
| `pssFallbackProcesses` | {'int': 1930} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
