# sandbox_telemetry_parse — 2026-12-10 20:21:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3868005 lines=8564
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8546 |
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
| `chromeBrowserPssKb` | {'int': 8546} |
| `chromeGpuPssKb` | {'int': 8546} |
| `chromeOtherPssKb` | {'int': 8546} |
| `chromeProcesses` | {'int': 8546} |
| `chromeProfiles` | {'int': 8546} |
| `chromeRendererMaxPssKb` | {'int': 8546} |
| `chromeRendererPssKb` | {'int': 8546} |
| `chromeRenderers` | {'int': 8546} |
| `chromeTabs` | {'int': 8546} |
| `chromeTabsProbedProfiles` | {'int': 8546} |
| `chromeUtilityPssKb` | {'int': 8546} |
| `desktopPssKb` | {'int': 8546} |
| `hostPssKb` | {'int': 8546} |
| `kind` | {'str': 8546} |
| `memAvailableKb` | {'int': 8546} |
| `memTotalKb` | {'int': 8546} |
| `otherPssKb` | {'int': 8546} |
| `processes` | {'int': 8546} |
| `pssFallbackProcesses` | {'int': 8546} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
