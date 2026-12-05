# sandbox_telemetry_parse — 2026-12-05 19:03:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1438645 lines=3191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3179 |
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
| `chromeBrowserPssKb` | {'int': 3179} |
| `chromeGpuPssKb` | {'int': 3179} |
| `chromeOtherPssKb` | {'int': 3179} |
| `chromeProcesses` | {'int': 3179} |
| `chromeProfiles` | {'int': 3179} |
| `chromeRendererMaxPssKb` | {'int': 3179} |
| `chromeRendererPssKb` | {'int': 3179} |
| `chromeRenderers` | {'int': 3179} |
| `chromeTabs` | {'int': 3179} |
| `chromeTabsProbedProfiles` | {'int': 3179} |
| `chromeUtilityPssKb` | {'int': 3179} |
| `desktopPssKb` | {'int': 3179} |
| `hostPssKb` | {'int': 3179} |
| `kind` | {'str': 3179} |
| `memAvailableKb` | {'int': 3179} |
| `memTotalKb` | {'int': 3179} |
| `otherPssKb` | {'int': 3179} |
| `processes` | {'int': 3179} |
| `pssFallbackProcesses` | {'int': 3179} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
