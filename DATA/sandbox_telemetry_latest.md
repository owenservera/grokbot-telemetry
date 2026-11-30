# sandbox_telemetry_parse — 2026-11-30 06:06:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1733609 lines=3838
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3830 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3830} |
| `chromeGpuPssKb` | {'int': 3830} |
| `chromeOtherPssKb` | {'int': 3830} |
| `chromeProcesses` | {'int': 3830} |
| `chromeProfiles` | {'int': 3830} |
| `chromeRendererMaxPssKb` | {'int': 3830} |
| `chromeRendererPssKb` | {'int': 3830} |
| `chromeRenderers` | {'int': 3830} |
| `chromeTabs` | {'int': 3830} |
| `chromeTabsProbedProfiles` | {'int': 3830} |
| `chromeUtilityPssKb` | {'int': 3830} |
| `desktopPssKb` | {'int': 3830} |
| `hostPssKb` | {'int': 3830} |
| `kind` | {'str': 3830} |
| `memAvailableKb` | {'int': 3830} |
| `memTotalKb` | {'int': 3830} |
| `otherPssKb` | {'int': 3830} |
| `processes` | {'int': 3830} |
| `pssFallbackProcesses` | {'int': 3830} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
