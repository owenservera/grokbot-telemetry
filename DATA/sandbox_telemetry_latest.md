# sandbox_telemetry_parse — 2026-12-05 23:08:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1515985 lines=3362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3350 |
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
| `chromeBrowserPssKb` | {'int': 3350} |
| `chromeGpuPssKb` | {'int': 3350} |
| `chromeOtherPssKb` | {'int': 3350} |
| `chromeProcesses` | {'int': 3350} |
| `chromeProfiles` | {'int': 3350} |
| `chromeRendererMaxPssKb` | {'int': 3350} |
| `chromeRendererPssKb` | {'int': 3350} |
| `chromeRenderers` | {'int': 3350} |
| `chromeTabs` | {'int': 3350} |
| `chromeTabsProbedProfiles` | {'int': 3350} |
| `chromeUtilityPssKb` | {'int': 3350} |
| `desktopPssKb` | {'int': 3350} |
| `hostPssKb` | {'int': 3350} |
| `kind` | {'str': 3350} |
| `memAvailableKb` | {'int': 3350} |
| `memTotalKb` | {'int': 3350} |
| `otherPssKb` | {'int': 3350} |
| `processes` | {'int': 3350} |
| `pssFallbackProcesses` | {'int': 3350} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
