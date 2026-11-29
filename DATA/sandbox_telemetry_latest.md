# sandbox_telemetry_parse — 2026-11-29 22:43:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1592943 lines=3527
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3519 |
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
| `chromeBrowserPssKb` | {'int': 3519} |
| `chromeGpuPssKb` | {'int': 3519} |
| `chromeOtherPssKb` | {'int': 3519} |
| `chromeProcesses` | {'int': 3519} |
| `chromeProfiles` | {'int': 3519} |
| `chromeRendererMaxPssKb` | {'int': 3519} |
| `chromeRendererPssKb` | {'int': 3519} |
| `chromeRenderers` | {'int': 3519} |
| `chromeTabs` | {'int': 3519} |
| `chromeTabsProbedProfiles` | {'int': 3519} |
| `chromeUtilityPssKb` | {'int': 3519} |
| `desktopPssKb` | {'int': 3519} |
| `hostPssKb` | {'int': 3519} |
| `kind` | {'str': 3519} |
| `memAvailableKb` | {'int': 3519} |
| `memTotalKb` | {'int': 3519} |
| `otherPssKb` | {'int': 3519} |
| `processes` | {'int': 3519} |
| `pssFallbackProcesses` | {'int': 3519} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
