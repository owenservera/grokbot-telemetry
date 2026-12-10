# sandbox_telemetry_parse — 2026-12-10 01:41:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3479865 lines=7705
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7689 |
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
| `chromeBrowserPssKb` | {'int': 7689} |
| `chromeGpuPssKb` | {'int': 7689} |
| `chromeOtherPssKb` | {'int': 7689} |
| `chromeProcesses` | {'int': 7689} |
| `chromeProfiles` | {'int': 7689} |
| `chromeRendererMaxPssKb` | {'int': 7689} |
| `chromeRendererPssKb` | {'int': 7689} |
| `chromeRenderers` | {'int': 7689} |
| `chromeTabs` | {'int': 7689} |
| `chromeTabsProbedProfiles` | {'int': 7689} |
| `chromeUtilityPssKb` | {'int': 7689} |
| `desktopPssKb` | {'int': 7689} |
| `hostPssKb` | {'int': 7689} |
| `kind` | {'str': 7689} |
| `memAvailableKb` | {'int': 7689} |
| `memTotalKb` | {'int': 7689} |
| `otherPssKb` | {'int': 7689} |
| `processes` | {'int': 7689} |
| `pssFallbackProcesses` | {'int': 7689} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
