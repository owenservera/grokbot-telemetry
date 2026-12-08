# sandbox_telemetry_parse — 2026-12-08 18:33:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2863974 lines=6342
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6328 |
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
| `chromeBrowserPssKb` | {'int': 6328} |
| `chromeGpuPssKb` | {'int': 6328} |
| `chromeOtherPssKb` | {'int': 6328} |
| `chromeProcesses` | {'int': 6328} |
| `chromeProfiles` | {'int': 6328} |
| `chromeRendererMaxPssKb` | {'int': 6328} |
| `chromeRendererPssKb` | {'int': 6328} |
| `chromeRenderers` | {'int': 6328} |
| `chromeTabs` | {'int': 6328} |
| `chromeTabsProbedProfiles` | {'int': 6328} |
| `chromeUtilityPssKb` | {'int': 6328} |
| `desktopPssKb` | {'int': 6328} |
| `hostPssKb` | {'int': 6328} |
| `kind` | {'str': 6328} |
| `memAvailableKb` | {'int': 6328} |
| `memTotalKb` | {'int': 6328} |
| `otherPssKb` | {'int': 6328} |
| `processes` | {'int': 6328} |
| `pssFallbackProcesses` | {'int': 6328} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
