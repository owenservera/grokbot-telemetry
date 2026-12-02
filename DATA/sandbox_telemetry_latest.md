# sandbox_telemetry_parse — 2026-12-02 13:44:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2790274 lines=6176
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6166 |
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
| `chromeBrowserPssKb` | {'int': 6166} |
| `chromeGpuPssKb` | {'int': 6166} |
| `chromeOtherPssKb` | {'int': 6166} |
| `chromeProcesses` | {'int': 6166} |
| `chromeProfiles` | {'int': 6166} |
| `chromeRendererMaxPssKb` | {'int': 6166} |
| `chromeRendererPssKb` | {'int': 6166} |
| `chromeRenderers` | {'int': 6166} |
| `chromeTabs` | {'int': 6166} |
| `chromeTabsProbedProfiles` | {'int': 6166} |
| `chromeUtilityPssKb` | {'int': 6166} |
| `desktopPssKb` | {'int': 6166} |
| `hostPssKb` | {'int': 6166} |
| `kind` | {'str': 6166} |
| `memAvailableKb` | {'int': 6166} |
| `memTotalKb` | {'int': 6166} |
| `otherPssKb` | {'int': 6166} |
| `processes` | {'int': 6166} |
| `pssFallbackProcesses` | {'int': 6166} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
