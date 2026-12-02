# sandbox_telemetry_parse — 2026-12-02 13:15:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2782138 lines=6158
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6148 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 6148} |
| `chromeGpuPssKb` | {'int': 6148} |
| `chromeOtherPssKb` | {'int': 6148} |
| `chromeProcesses` | {'int': 6148} |
| `chromeProfiles` | {'int': 6148} |
| `chromeRendererMaxPssKb` | {'int': 6148} |
| `chromeRendererPssKb` | {'int': 6148} |
| `chromeRenderers` | {'int': 6148} |
| `chromeTabs` | {'int': 6148} |
| `chromeTabsProbedProfiles` | {'int': 6148} |
| `chromeUtilityPssKb` | {'int': 6148} |
| `desktopPssKb` | {'int': 6148} |
| `hostPssKb` | {'int': 6148} |
| `kind` | {'str': 6148} |
| `memAvailableKb` | {'int': 6148} |
| `memTotalKb` | {'int': 6148} |
| `otherPssKb` | {'int': 6148} |
| `processes` | {'int': 6148} |
| `pssFallbackProcesses` | {'int': 6148} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
