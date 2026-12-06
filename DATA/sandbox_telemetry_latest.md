# sandbox_telemetry_parse — 2026-12-06 23:19:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1981925 lines=4392
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4380 |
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
| `chromeBrowserPssKb` | {'int': 4380} |
| `chromeGpuPssKb` | {'int': 4380} |
| `chromeOtherPssKb` | {'int': 4380} |
| `chromeProcesses` | {'int': 4380} |
| `chromeProfiles` | {'int': 4380} |
| `chromeRendererMaxPssKb` | {'int': 4380} |
| `chromeRendererPssKb` | {'int': 4380} |
| `chromeRenderers` | {'int': 4380} |
| `chromeTabs` | {'int': 4380} |
| `chromeTabsProbedProfiles` | {'int': 4380} |
| `chromeUtilityPssKb` | {'int': 4380} |
| `desktopPssKb` | {'int': 4380} |
| `hostPssKb` | {'int': 4380} |
| `kind` | {'str': 4380} |
| `memAvailableKb` | {'int': 4380} |
| `memTotalKb` | {'int': 4380} |
| `otherPssKb` | {'int': 4380} |
| `processes` | {'int': 4380} |
| `pssFallbackProcesses` | {'int': 4380} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
