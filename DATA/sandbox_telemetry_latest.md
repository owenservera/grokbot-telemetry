# sandbox_telemetry_parse — 2026-11-29 04:28:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1213254 lines=2688
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2680 |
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
| `chromeBrowserPssKb` | {'int': 2680} |
| `chromeGpuPssKb` | {'int': 2680} |
| `chromeOtherPssKb` | {'int': 2680} |
| `chromeProcesses` | {'int': 2680} |
| `chromeProfiles` | {'int': 2680} |
| `chromeRendererMaxPssKb` | {'int': 2680} |
| `chromeRendererPssKb` | {'int': 2680} |
| `chromeRenderers` | {'int': 2680} |
| `chromeTabs` | {'int': 2680} |
| `chromeTabsProbedProfiles` | {'int': 2680} |
| `chromeUtilityPssKb` | {'int': 2680} |
| `desktopPssKb` | {'int': 2680} |
| `hostPssKb` | {'int': 2680} |
| `kind` | {'str': 2680} |
| `memAvailableKb` | {'int': 2680} |
| `memTotalKb` | {'int': 2680} |
| `otherPssKb` | {'int': 2680} |
| `processes` | {'int': 2680} |
| `pssFallbackProcesses` | {'int': 2680} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
