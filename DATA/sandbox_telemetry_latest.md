# sandbox_telemetry_parse — 2026-12-02 21:57:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=134222 lines=305
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 295 |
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
| `chromeBrowserPssKb` | {'int': 295} |
| `chromeGpuPssKb` | {'int': 295} |
| `chromeOtherPssKb` | {'int': 295} |
| `chromeProcesses` | {'int': 295} |
| `chromeProfiles` | {'int': 295} |
| `chromeRendererMaxPssKb` | {'int': 295} |
| `chromeRendererPssKb` | {'int': 295} |
| `chromeRenderers` | {'int': 295} |
| `chromeTabs` | {'int': 295} |
| `chromeTabsProbedProfiles` | {'int': 295} |
| `chromeUtilityPssKb` | {'int': 295} |
| `desktopPssKb` | {'int': 295} |
| `hostPssKb` | {'int': 295} |
| `kind` | {'str': 295} |
| `memAvailableKb` | {'int': 295} |
| `memTotalKb` | {'int': 295} |
| `otherPssKb` | {'int': 295} |
| `processes` | {'int': 295} |
| `pssFallbackProcesses` | {'int': 295} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
