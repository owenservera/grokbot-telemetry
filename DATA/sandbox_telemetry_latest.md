# sandbox_telemetry_parse — 2026-12-02 03:43:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2599000 lines=5753
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5743 |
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
| `chromeBrowserPssKb` | {'int': 5743} |
| `chromeGpuPssKb` | {'int': 5743} |
| `chromeOtherPssKb` | {'int': 5743} |
| `chromeProcesses` | {'int': 5743} |
| `chromeProfiles` | {'int': 5743} |
| `chromeRendererMaxPssKb` | {'int': 5743} |
| `chromeRendererPssKb` | {'int': 5743} |
| `chromeRenderers` | {'int': 5743} |
| `chromeTabs` | {'int': 5743} |
| `chromeTabsProbedProfiles` | {'int': 5743} |
| `chromeUtilityPssKb` | {'int': 5743} |
| `desktopPssKb` | {'int': 5743} |
| `hostPssKb` | {'int': 5743} |
| `kind` | {'str': 5743} |
| `memAvailableKb` | {'int': 5743} |
| `memTotalKb` | {'int': 5743} |
| `otherPssKb` | {'int': 5743} |
| `processes` | {'int': 5743} |
| `pssFallbackProcesses` | {'int': 5743} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
