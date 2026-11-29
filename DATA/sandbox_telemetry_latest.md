# sandbox_telemetry_parse — 2026-11-29 03:33:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1195169 lines=2648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2640 |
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
| `chromeBrowserPssKb` | {'int': 2640} |
| `chromeGpuPssKb` | {'int': 2640} |
| `chromeOtherPssKb` | {'int': 2640} |
| `chromeProcesses` | {'int': 2640} |
| `chromeProfiles` | {'int': 2640} |
| `chromeRendererMaxPssKb` | {'int': 2640} |
| `chromeRendererPssKb` | {'int': 2640} |
| `chromeRenderers` | {'int': 2640} |
| `chromeTabs` | {'int': 2640} |
| `chromeTabsProbedProfiles` | {'int': 2640} |
| `chromeUtilityPssKb` | {'int': 2640} |
| `desktopPssKb` | {'int': 2640} |
| `hostPssKb` | {'int': 2640} |
| `kind` | {'str': 2640} |
| `memAvailableKb` | {'int': 2640} |
| `memTotalKb` | {'int': 2640} |
| `otherPssKb` | {'int': 2640} |
| `processes` | {'int': 2640} |
| `pssFallbackProcesses` | {'int': 2640} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
