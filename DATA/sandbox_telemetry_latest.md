# sandbox_telemetry_parse — 2026-12-09 05:34:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3084705 lines=6830
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6816 |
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
| `chromeBrowserPssKb` | {'int': 6816} |
| `chromeGpuPssKb` | {'int': 6816} |
| `chromeOtherPssKb` | {'int': 6816} |
| `chromeProcesses` | {'int': 6816} |
| `chromeProfiles` | {'int': 6816} |
| `chromeRendererMaxPssKb` | {'int': 6816} |
| `chromeRendererPssKb` | {'int': 6816} |
| `chromeRenderers` | {'int': 6816} |
| `chromeTabs` | {'int': 6816} |
| `chromeTabsProbedProfiles` | {'int': 6816} |
| `chromeUtilityPssKb` | {'int': 6816} |
| `desktopPssKb` | {'int': 6816} |
| `hostPssKb` | {'int': 6816} |
| `kind` | {'str': 6816} |
| `memAvailableKb` | {'int': 6816} |
| `memTotalKb` | {'int': 6816} |
| `otherPssKb` | {'int': 6816} |
| `processes` | {'int': 6816} |
| `pssFallbackProcesses` | {'int': 6816} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
