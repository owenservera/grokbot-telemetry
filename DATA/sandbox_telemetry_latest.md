# sandbox_telemetry_parse — 2026-12-05 10:52:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1293478 lines=2870
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2858 |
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
| `chromeBrowserPssKb` | {'int': 2858} |
| `chromeGpuPssKb` | {'int': 2858} |
| `chromeOtherPssKb` | {'int': 2858} |
| `chromeProcesses` | {'int': 2858} |
| `chromeProfiles` | {'int': 2858} |
| `chromeRendererMaxPssKb` | {'int': 2858} |
| `chromeRendererPssKb` | {'int': 2858} |
| `chromeRenderers` | {'int': 2858} |
| `chromeTabs` | {'int': 2858} |
| `chromeTabsProbedProfiles` | {'int': 2858} |
| `chromeUtilityPssKb` | {'int': 2858} |
| `desktopPssKb` | {'int': 2858} |
| `hostPssKb` | {'int': 2858} |
| `kind` | {'str': 2858} |
| `memAvailableKb` | {'int': 2858} |
| `memTotalKb` | {'int': 2858} |
| `otherPssKb` | {'int': 2858} |
| `processes` | {'int': 2858} |
| `pssFallbackProcesses` | {'int': 2858} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
