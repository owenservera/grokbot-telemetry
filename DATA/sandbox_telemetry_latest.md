# sandbox_telemetry_parse — 2026-12-08 14:42:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2793667 lines=6185
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6173 |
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
| `chromeBrowserPssKb` | {'int': 6173} |
| `chromeGpuPssKb` | {'int': 6173} |
| `chromeOtherPssKb` | {'int': 6173} |
| `chromeProcesses` | {'int': 6173} |
| `chromeProfiles` | {'int': 6173} |
| `chromeRendererMaxPssKb` | {'int': 6173} |
| `chromeRendererPssKb` | {'int': 6173} |
| `chromeRenderers` | {'int': 6173} |
| `chromeTabs` | {'int': 6173} |
| `chromeTabsProbedProfiles` | {'int': 6173} |
| `chromeUtilityPssKb` | {'int': 6173} |
| `desktopPssKb` | {'int': 6173} |
| `hostPssKb` | {'int': 6173} |
| `kind` | {'str': 6173} |
| `memAvailableKb` | {'int': 6173} |
| `memTotalKb` | {'int': 6173} |
| `otherPssKb` | {'int': 6173} |
| `processes` | {'int': 6173} |
| `pssFallbackProcesses` | {'int': 6173} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
