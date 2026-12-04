# sandbox_telemetry_parse — 2026-12-05 00:43:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1117596 lines=2481
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2469 |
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
| `chromeBrowserPssKb` | {'int': 2469} |
| `chromeGpuPssKb` | {'int': 2469} |
| `chromeOtherPssKb` | {'int': 2469} |
| `chromeProcesses` | {'int': 2469} |
| `chromeProfiles` | {'int': 2469} |
| `chromeRendererMaxPssKb` | {'int': 2469} |
| `chromeRendererPssKb` | {'int': 2469} |
| `chromeRenderers` | {'int': 2469} |
| `chromeTabs` | {'int': 2469} |
| `chromeTabsProbedProfiles` | {'int': 2469} |
| `chromeUtilityPssKb` | {'int': 2469} |
| `desktopPssKb` | {'int': 2469} |
| `hostPssKb` | {'int': 2469} |
| `kind` | {'str': 2469} |
| `memAvailableKb` | {'int': 2469} |
| `memTotalKb` | {'int': 2469} |
| `otherPssKb` | {'int': 2469} |
| `processes` | {'int': 2469} |
| `pssFallbackProcesses` | {'int': 2469} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
