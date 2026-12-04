# sandbox_telemetry_parse — 2026-12-04 21:00:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1050218 lines=2332
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2320 |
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
| `chromeBrowserPssKb` | {'int': 2320} |
| `chromeGpuPssKb` | {'int': 2320} |
| `chromeOtherPssKb` | {'int': 2320} |
| `chromeProcesses` | {'int': 2320} |
| `chromeProfiles` | {'int': 2320} |
| `chromeRendererMaxPssKb` | {'int': 2320} |
| `chromeRendererPssKb` | {'int': 2320} |
| `chromeRenderers` | {'int': 2320} |
| `chromeTabs` | {'int': 2320} |
| `chromeTabsProbedProfiles` | {'int': 2320} |
| `chromeUtilityPssKb` | {'int': 2320} |
| `desktopPssKb` | {'int': 2320} |
| `hostPssKb` | {'int': 2320} |
| `kind` | {'str': 2320} |
| `memAvailableKb` | {'int': 2320} |
| `memTotalKb` | {'int': 2320} |
| `otherPssKb` | {'int': 2320} |
| `processes` | {'int': 2320} |
| `pssFallbackProcesses` | {'int': 2320} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
