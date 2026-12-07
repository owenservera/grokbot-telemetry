# sandbox_telemetry_parse — 2026-12-07 01:52:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2033093 lines=4505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4493 |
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
| `chromeBrowserPssKb` | {'int': 4493} |
| `chromeGpuPssKb` | {'int': 4493} |
| `chromeOtherPssKb` | {'int': 4493} |
| `chromeProcesses` | {'int': 4493} |
| `chromeProfiles` | {'int': 4493} |
| `chromeRendererMaxPssKb` | {'int': 4493} |
| `chromeRendererPssKb` | {'int': 4493} |
| `chromeRenderers` | {'int': 4493} |
| `chromeTabs` | {'int': 4493} |
| `chromeTabsProbedProfiles` | {'int': 4493} |
| `chromeUtilityPssKb` | {'int': 4493} |
| `desktopPssKb` | {'int': 4493} |
| `hostPssKb` | {'int': 4493} |
| `kind` | {'str': 4493} |
| `memAvailableKb` | {'int': 4493} |
| `memTotalKb` | {'int': 4493} |
| `otherPssKb` | {'int': 4493} |
| `processes` | {'int': 4493} |
| `pssFallbackProcesses` | {'int': 4493} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
