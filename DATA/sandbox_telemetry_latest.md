# sandbox_telemetry_parse — 2026-12-06 17:32:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1865653 lines=4135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4123 |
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
| `chromeBrowserPssKb` | {'int': 4123} |
| `chromeGpuPssKb` | {'int': 4123} |
| `chromeOtherPssKb` | {'int': 4123} |
| `chromeProcesses` | {'int': 4123} |
| `chromeProfiles` | {'int': 4123} |
| `chromeRendererMaxPssKb` | {'int': 4123} |
| `chromeRendererPssKb` | {'int': 4123} |
| `chromeRenderers` | {'int': 4123} |
| `chromeTabs` | {'int': 4123} |
| `chromeTabsProbedProfiles` | {'int': 4123} |
| `chromeUtilityPssKb` | {'int': 4123} |
| `desktopPssKb` | {'int': 4123} |
| `hostPssKb` | {'int': 4123} |
| `kind` | {'str': 4123} |
| `memAvailableKb` | {'int': 4123} |
| `memTotalKb` | {'int': 4123} |
| `otherPssKb` | {'int': 4123} |
| `processes` | {'int': 4123} |
| `pssFallbackProcesses` | {'int': 4123} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
