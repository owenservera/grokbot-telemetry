# sandbox_telemetry_parse — 2026-11-29 08:25:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1299667 lines=2879
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2871 |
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
| `chromeBrowserPssKb` | {'int': 2871} |
| `chromeGpuPssKb` | {'int': 2871} |
| `chromeOtherPssKb` | {'int': 2871} |
| `chromeProcesses` | {'int': 2871} |
| `chromeProfiles` | {'int': 2871} |
| `chromeRendererMaxPssKb` | {'int': 2871} |
| `chromeRendererPssKb` | {'int': 2871} |
| `chromeRenderers` | {'int': 2871} |
| `chromeTabs` | {'int': 2871} |
| `chromeTabsProbedProfiles` | {'int': 2871} |
| `chromeUtilityPssKb` | {'int': 2871} |
| `desktopPssKb` | {'int': 2871} |
| `hostPssKb` | {'int': 2871} |
| `kind` | {'str': 2871} |
| `memAvailableKb` | {'int': 2871} |
| `memTotalKb` | {'int': 2871} |
| `otherPssKb` | {'int': 2871} |
| `processes` | {'int': 2871} |
| `pssFallbackProcesses` | {'int': 2871} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
