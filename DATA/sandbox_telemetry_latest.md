# sandbox_telemetry_parse — 2026-12-01 03:25:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2147097 lines=4752
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4744 |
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
| `chromeBrowserPssKb` | {'int': 4744} |
| `chromeGpuPssKb` | {'int': 4744} |
| `chromeOtherPssKb` | {'int': 4744} |
| `chromeProcesses` | {'int': 4744} |
| `chromeProfiles` | {'int': 4744} |
| `chromeRendererMaxPssKb` | {'int': 4744} |
| `chromeRendererPssKb` | {'int': 4744} |
| `chromeRenderers` | {'int': 4744} |
| `chromeTabs` | {'int': 4744} |
| `chromeTabsProbedProfiles` | {'int': 4744} |
| `chromeUtilityPssKb` | {'int': 4744} |
| `desktopPssKb` | {'int': 4744} |
| `hostPssKb` | {'int': 4744} |
| `kind` | {'str': 4744} |
| `memAvailableKb` | {'int': 4744} |
| `memTotalKb` | {'int': 4744} |
| `otherPssKb` | {'int': 4744} |
| `processes` | {'int': 4744} |
| `pssFallbackProcesses` | {'int': 4744} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
