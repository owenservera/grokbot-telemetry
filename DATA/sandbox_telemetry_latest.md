# sandbox_telemetry_parse — 2026-12-08 00:16:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2488674 lines=5511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5499 |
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
| `chromeBrowserPssKb` | {'int': 5499} |
| `chromeGpuPssKb` | {'int': 5499} |
| `chromeOtherPssKb` | {'int': 5499} |
| `chromeProcesses` | {'int': 5499} |
| `chromeProfiles` | {'int': 5499} |
| `chromeRendererMaxPssKb` | {'int': 5499} |
| `chromeRendererPssKb` | {'int': 5499} |
| `chromeRenderers` | {'int': 5499} |
| `chromeTabs` | {'int': 5499} |
| `chromeTabsProbedProfiles` | {'int': 5499} |
| `chromeUtilityPssKb` | {'int': 5499} |
| `desktopPssKb` | {'int': 5499} |
| `hostPssKb` | {'int': 5499} |
| `kind` | {'str': 5499} |
| `memAvailableKb` | {'int': 5499} |
| `memTotalKb` | {'int': 5499} |
| `otherPssKb` | {'int': 5499} |
| `processes` | {'int': 5499} |
| `pssFallbackProcesses` | {'int': 5499} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
