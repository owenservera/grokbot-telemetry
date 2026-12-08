# sandbox_telemetry_parse — 2026-12-08 05:00:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2594169 lines=5744
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5732 |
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
| `chromeBrowserPssKb` | {'int': 5732} |
| `chromeGpuPssKb` | {'int': 5732} |
| `chromeOtherPssKb` | {'int': 5732} |
| `chromeProcesses` | {'int': 5732} |
| `chromeProfiles` | {'int': 5732} |
| `chromeRendererMaxPssKb` | {'int': 5732} |
| `chromeRendererPssKb` | {'int': 5732} |
| `chromeRenderers` | {'int': 5732} |
| `chromeTabs` | {'int': 5732} |
| `chromeTabsProbedProfiles` | {'int': 5732} |
| `chromeUtilityPssKb` | {'int': 5732} |
| `desktopPssKb` | {'int': 5732} |
| `hostPssKb` | {'int': 5732} |
| `kind` | {'str': 5732} |
| `memAvailableKb` | {'int': 5732} |
| `memTotalKb` | {'int': 5732} |
| `otherPssKb` | {'int': 5732} |
| `processes` | {'int': 5732} |
| `pssFallbackProcesses` | {'int': 5732} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
