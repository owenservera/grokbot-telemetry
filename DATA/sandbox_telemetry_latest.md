# sandbox_telemetry_parse — 2026-12-10 05:36:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3565344 lines=7894
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7878 |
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
| `chromeBrowserPssKb` | {'int': 7878} |
| `chromeGpuPssKb` | {'int': 7878} |
| `chromeOtherPssKb` | {'int': 7878} |
| `chromeProcesses` | {'int': 7878} |
| `chromeProfiles` | {'int': 7878} |
| `chromeRendererMaxPssKb` | {'int': 7878} |
| `chromeRendererPssKb` | {'int': 7878} |
| `chromeRenderers` | {'int': 7878} |
| `chromeTabs` | {'int': 7878} |
| `chromeTabsProbedProfiles` | {'int': 7878} |
| `chromeUtilityPssKb` | {'int': 7878} |
| `desktopPssKb` | {'int': 7878} |
| `hostPssKb` | {'int': 7878} |
| `kind` | {'str': 7878} |
| `memAvailableKb` | {'int': 7878} |
| `memTotalKb` | {'int': 7878} |
| `otherPssKb` | {'int': 7878} |
| `processes` | {'int': 7878} |
| `pssFallbackProcesses` | {'int': 7878} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
