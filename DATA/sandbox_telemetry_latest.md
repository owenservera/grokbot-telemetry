# sandbox_telemetry_parse — 2026-12-02 07:18:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2666832 lines=5903
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5893 |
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
| `chromeBrowserPssKb` | {'int': 5893} |
| `chromeGpuPssKb` | {'int': 5893} |
| `chromeOtherPssKb` | {'int': 5893} |
| `chromeProcesses` | {'int': 5893} |
| `chromeProfiles` | {'int': 5893} |
| `chromeRendererMaxPssKb` | {'int': 5893} |
| `chromeRendererPssKb` | {'int': 5893} |
| `chromeRenderers` | {'int': 5893} |
| `chromeTabs` | {'int': 5893} |
| `chromeTabsProbedProfiles` | {'int': 5893} |
| `chromeUtilityPssKb` | {'int': 5893} |
| `desktopPssKb` | {'int': 5893} |
| `hostPssKb` | {'int': 5893} |
| `kind` | {'str': 5893} |
| `memAvailableKb` | {'int': 5893} |
| `memTotalKb` | {'int': 5893} |
| `otherPssKb` | {'int': 5893} |
| `processes` | {'int': 5893} |
| `pssFallbackProcesses` | {'int': 5893} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
