# sandbox_telemetry_parse — 2026-12-05 01:17:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1128446 lines=2505
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2493 |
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
| `chromeBrowserPssKb` | {'int': 2493} |
| `chromeGpuPssKb` | {'int': 2493} |
| `chromeOtherPssKb` | {'int': 2493} |
| `chromeProcesses` | {'int': 2493} |
| `chromeProfiles` | {'int': 2493} |
| `chromeRendererMaxPssKb` | {'int': 2493} |
| `chromeRendererPssKb` | {'int': 2493} |
| `chromeRenderers` | {'int': 2493} |
| `chromeTabs` | {'int': 2493} |
| `chromeTabsProbedProfiles` | {'int': 2493} |
| `chromeUtilityPssKb` | {'int': 2493} |
| `desktopPssKb` | {'int': 2493} |
| `hostPssKb` | {'int': 2493} |
| `kind` | {'str': 2493} |
| `memAvailableKb` | {'int': 2493} |
| `memTotalKb` | {'int': 2493} |
| `otherPssKb` | {'int': 2493} |
| `processes` | {'int': 2493} |
| `pssFallbackProcesses` | {'int': 2493} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
