# sandbox_telemetry_parse — 2026-12-09 13:43:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3246144 lines=7187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7173 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7173} |
| `chromeGpuPssKb` | {'int': 7173} |
| `chromeOtherPssKb` | {'int': 7173} |
| `chromeProcesses` | {'int': 7173} |
| `chromeProfiles` | {'int': 7173} |
| `chromeRendererMaxPssKb` | {'int': 7173} |
| `chromeRendererPssKb` | {'int': 7173} |
| `chromeRenderers` | {'int': 7173} |
| `chromeTabs` | {'int': 7173} |
| `chromeTabsProbedProfiles` | {'int': 7173} |
| `chromeUtilityPssKb` | {'int': 7173} |
| `desktopPssKb` | {'int': 7173} |
| `hostPssKb` | {'int': 7173} |
| `kind` | {'str': 7173} |
| `memAvailableKb` | {'int': 7173} |
| `memTotalKb` | {'int': 7173} |
| `otherPssKb` | {'int': 7173} |
| `processes` | {'int': 7173} |
| `pssFallbackProcesses` | {'int': 7173} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
