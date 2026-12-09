# sandbox_telemetry_parse — 2026-12-09 06:01:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3093746 lines=6850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6836 |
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
| `chromeBrowserPssKb` | {'int': 6836} |
| `chromeGpuPssKb` | {'int': 6836} |
| `chromeOtherPssKb` | {'int': 6836} |
| `chromeProcesses` | {'int': 6836} |
| `chromeProfiles` | {'int': 6836} |
| `chromeRendererMaxPssKb` | {'int': 6836} |
| `chromeRendererPssKb` | {'int': 6836} |
| `chromeRenderers` | {'int': 6836} |
| `chromeTabs` | {'int': 6836} |
| `chromeTabsProbedProfiles` | {'int': 6836} |
| `chromeUtilityPssKb` | {'int': 6836} |
| `desktopPssKb` | {'int': 6836} |
| `hostPssKb` | {'int': 6836} |
| `kind` | {'str': 6836} |
| `memAvailableKb` | {'int': 6836} |
| `memTotalKb` | {'int': 6836} |
| `otherPssKb` | {'int': 6836} |
| `processes` | {'int': 6836} |
| `pssFallbackProcesses` | {'int': 6836} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
