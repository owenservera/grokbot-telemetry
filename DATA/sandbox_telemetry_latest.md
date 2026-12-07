# sandbox_telemetry_parse — 2026-12-07 19:33:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2396744 lines=5308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5296 |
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
| `chromeBrowserPssKb` | {'int': 5296} |
| `chromeGpuPssKb` | {'int': 5296} |
| `chromeOtherPssKb` | {'int': 5296} |
| `chromeProcesses` | {'int': 5296} |
| `chromeProfiles` | {'int': 5296} |
| `chromeRendererMaxPssKb` | {'int': 5296} |
| `chromeRendererPssKb` | {'int': 5296} |
| `chromeRenderers` | {'int': 5296} |
| `chromeTabs` | {'int': 5296} |
| `chromeTabsProbedProfiles` | {'int': 5296} |
| `chromeUtilityPssKb` | {'int': 5296} |
| `desktopPssKb` | {'int': 5296} |
| `hostPssKb` | {'int': 5296} |
| `kind` | {'str': 5296} |
| `memAvailableKb` | {'int': 5296} |
| `memTotalKb` | {'int': 5296} |
| `otherPssKb` | {'int': 5296} |
| `processes` | {'int': 5296} |
| `pssFallbackProcesses` | {'int': 5296} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
