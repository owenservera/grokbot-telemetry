# sandbox_telemetry_parse — 2026-12-09 22:31:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3416994 lines=7566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7550 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7550} |
| `chromeGpuPssKb` | {'int': 7550} |
| `chromeOtherPssKb` | {'int': 7550} |
| `chromeProcesses` | {'int': 7550} |
| `chromeProfiles` | {'int': 7550} |
| `chromeRendererMaxPssKb` | {'int': 7550} |
| `chromeRendererPssKb` | {'int': 7550} |
| `chromeRenderers` | {'int': 7550} |
| `chromeTabs` | {'int': 7550} |
| `chromeTabsProbedProfiles` | {'int': 7550} |
| `chromeUtilityPssKb` | {'int': 7550} |
| `desktopPssKb` | {'int': 7550} |
| `hostPssKb` | {'int': 7550} |
| `kind` | {'str': 7550} |
| `memAvailableKb` | {'int': 7550} |
| `memTotalKb` | {'int': 7550} |
| `otherPssKb` | {'int': 7550} |
| `processes` | {'int': 7550} |
| `pssFallbackProcesses` | {'int': 7550} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
