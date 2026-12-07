# sandbox_telemetry_parse — 2026-12-07 16:51:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2342400 lines=5188
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5176 |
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
| `chromeBrowserPssKb` | {'int': 5176} |
| `chromeGpuPssKb` | {'int': 5176} |
| `chromeOtherPssKb` | {'int': 5176} |
| `chromeProcesses` | {'int': 5176} |
| `chromeProfiles` | {'int': 5176} |
| `chromeRendererMaxPssKb` | {'int': 5176} |
| `chromeRendererPssKb` | {'int': 5176} |
| `chromeRenderers` | {'int': 5176} |
| `chromeTabs` | {'int': 5176} |
| `chromeTabsProbedProfiles` | {'int': 5176} |
| `chromeUtilityPssKb` | {'int': 5176} |
| `desktopPssKb` | {'int': 5176} |
| `hostPssKb` | {'int': 5176} |
| `kind` | {'str': 5176} |
| `memAvailableKb` | {'int': 5176} |
| `memTotalKb` | {'int': 5176} |
| `otherPssKb` | {'int': 5176} |
| `processes` | {'int': 5176} |
| `pssFallbackProcesses` | {'int': 5176} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
