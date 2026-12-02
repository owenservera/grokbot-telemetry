# sandbox_telemetry_parse — 2026-12-02 23:27:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=167258 lines=378
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 368 |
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
| `chromeBrowserPssKb` | {'int': 368} |
| `chromeGpuPssKb` | {'int': 368} |
| `chromeOtherPssKb` | {'int': 368} |
| `chromeProcesses` | {'int': 368} |
| `chromeProfiles` | {'int': 368} |
| `chromeRendererMaxPssKb` | {'int': 368} |
| `chromeRendererPssKb` | {'int': 368} |
| `chromeRenderers` | {'int': 368} |
| `chromeTabs` | {'int': 368} |
| `chromeTabsProbedProfiles` | {'int': 368} |
| `chromeUtilityPssKb` | {'int': 368} |
| `desktopPssKb` | {'int': 368} |
| `hostPssKb` | {'int': 368} |
| `kind` | {'str': 368} |
| `memAvailableKb` | {'int': 368} |
| `memTotalKb` | {'int': 368} |
| `otherPssKb` | {'int': 368} |
| `processes` | {'int': 368} |
| `pssFallbackProcesses` | {'int': 368} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
