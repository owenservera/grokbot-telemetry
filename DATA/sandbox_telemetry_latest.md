# sandbox_telemetry_parse — 2026-12-04 10:27:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=841286 lines=1870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1858 |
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
| `chromeBrowserPssKb` | {'int': 1858} |
| `chromeGpuPssKb` | {'int': 1858} |
| `chromeOtherPssKb` | {'int': 1858} |
| `chromeProcesses` | {'int': 1858} |
| `chromeProfiles` | {'int': 1858} |
| `chromeRendererMaxPssKb` | {'int': 1858} |
| `chromeRendererPssKb` | {'int': 1858} |
| `chromeRenderers` | {'int': 1858} |
| `chromeTabs` | {'int': 1858} |
| `chromeTabsProbedProfiles` | {'int': 1858} |
| `chromeUtilityPssKb` | {'int': 1858} |
| `desktopPssKb` | {'int': 1858} |
| `hostPssKb` | {'int': 1858} |
| `kind` | {'str': 1858} |
| `memAvailableKb` | {'int': 1858} |
| `memTotalKb` | {'int': 1858} |
| `otherPssKb` | {'int': 1858} |
| `processes` | {'int': 1858} |
| `pssFallbackProcesses` | {'int': 1858} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
