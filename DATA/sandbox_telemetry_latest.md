# sandbox_telemetry_parse — 2026-12-09 01:44:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3010998 lines=6667
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6653 |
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
| `chromeBrowserPssKb` | {'int': 6653} |
| `chromeGpuPssKb` | {'int': 6653} |
| `chromeOtherPssKb` | {'int': 6653} |
| `chromeProcesses` | {'int': 6653} |
| `chromeProfiles` | {'int': 6653} |
| `chromeRendererMaxPssKb` | {'int': 6653} |
| `chromeRendererPssKb` | {'int': 6653} |
| `chromeRenderers` | {'int': 6653} |
| `chromeTabs` | {'int': 6653} |
| `chromeTabsProbedProfiles` | {'int': 6653} |
| `chromeUtilityPssKb` | {'int': 6653} |
| `desktopPssKb` | {'int': 6653} |
| `hostPssKb` | {'int': 6653} |
| `kind` | {'str': 6653} |
| `memAvailableKb` | {'int': 6653} |
| `memTotalKb` | {'int': 6653} |
| `otherPssKb` | {'int': 6653} |
| `processes` | {'int': 6653} |
| `pssFallbackProcesses` | {'int': 6653} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
