# sandbox_telemetry_parse — 2026-12-05 06:44:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1221591 lines=2711
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2699 |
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
| `chromeBrowserPssKb` | {'int': 2699} |
| `chromeGpuPssKb` | {'int': 2699} |
| `chromeOtherPssKb` | {'int': 2699} |
| `chromeProcesses` | {'int': 2699} |
| `chromeProfiles` | {'int': 2699} |
| `chromeRendererMaxPssKb` | {'int': 2699} |
| `chromeRendererPssKb` | {'int': 2699} |
| `chromeRenderers` | {'int': 2699} |
| `chromeTabs` | {'int': 2699} |
| `chromeTabsProbedProfiles` | {'int': 2699} |
| `chromeUtilityPssKb` | {'int': 2699} |
| `desktopPssKb` | {'int': 2699} |
| `hostPssKb` | {'int': 2699} |
| `kind` | {'str': 2699} |
| `memAvailableKb` | {'int': 2699} |
| `memTotalKb` | {'int': 2699} |
| `otherPssKb` | {'int': 2699} |
| `processes` | {'int': 2699} |
| `pssFallbackProcesses` | {'int': 2699} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
