# sandbox_telemetry_parse — 2026-12-06 12:44:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1772432 lines=3929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3917 |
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
| `chromeBrowserPssKb` | {'int': 3917} |
| `chromeGpuPssKb` | {'int': 3917} |
| `chromeOtherPssKb` | {'int': 3917} |
| `chromeProcesses` | {'int': 3917} |
| `chromeProfiles` | {'int': 3917} |
| `chromeRendererMaxPssKb` | {'int': 3917} |
| `chromeRendererPssKb` | {'int': 3917} |
| `chromeRenderers` | {'int': 3917} |
| `chromeTabs` | {'int': 3917} |
| `chromeTabsProbedProfiles` | {'int': 3917} |
| `chromeUtilityPssKb` | {'int': 3917} |
| `desktopPssKb` | {'int': 3917} |
| `hostPssKb` | {'int': 3917} |
| `kind` | {'str': 3917} |
| `memAvailableKb` | {'int': 3917} |
| `memTotalKb` | {'int': 3917} |
| `otherPssKb` | {'int': 3917} |
| `processes` | {'int': 3917} |
| `pssFallbackProcesses` | {'int': 3917} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
