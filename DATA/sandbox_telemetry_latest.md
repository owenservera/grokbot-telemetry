# sandbox_telemetry_parse — 2026-12-10 09:04:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3638238 lines=8055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8039 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8039} |
| `chromeGpuPssKb` | {'int': 8039} |
| `chromeOtherPssKb` | {'int': 8039} |
| `chromeProcesses` | {'int': 8039} |
| `chromeProfiles` | {'int': 8039} |
| `chromeRendererMaxPssKb` | {'int': 8039} |
| `chromeRendererPssKb` | {'int': 8039} |
| `chromeRenderers` | {'int': 8039} |
| `chromeTabs` | {'int': 8039} |
| `chromeTabsProbedProfiles` | {'int': 8039} |
| `chromeUtilityPssKb` | {'int': 8039} |
| `desktopPssKb` | {'int': 8039} |
| `hostPssKb` | {'int': 8039} |
| `kind` | {'str': 8039} |
| `memAvailableKb` | {'int': 8039} |
| `memTotalKb` | {'int': 8039} |
| `otherPssKb` | {'int': 8039} |
| `processes` | {'int': 8039} |
| `pssFallbackProcesses` | {'int': 8039} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
