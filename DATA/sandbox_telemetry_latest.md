# sandbox_telemetry_parse — 2026-12-11 00:32:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3952249 lines=8750
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8732 |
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
| `chromeBrowserPssKb` | {'int': 8732} |
| `chromeGpuPssKb` | {'int': 8732} |
| `chromeOtherPssKb` | {'int': 8732} |
| `chromeProcesses` | {'int': 8732} |
| `chromeProfiles` | {'int': 8732} |
| `chromeRendererMaxPssKb` | {'int': 8732} |
| `chromeRendererPssKb` | {'int': 8732} |
| `chromeRenderers` | {'int': 8732} |
| `chromeTabs` | {'int': 8732} |
| `chromeTabsProbedProfiles` | {'int': 8732} |
| `chromeUtilityPssKb` | {'int': 8732} |
| `desktopPssKb` | {'int': 8732} |
| `hostPssKb` | {'int': 8732} |
| `kind` | {'str': 8732} |
| `memAvailableKb` | {'int': 8732} |
| `memTotalKb` | {'int': 8732} |
| `otherPssKb` | {'int': 8732} |
| `processes` | {'int': 8732} |
| `pssFallbackProcesses` | {'int': 8732} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
