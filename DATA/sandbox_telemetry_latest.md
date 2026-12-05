# sandbox_telemetry_parse — 2026-12-05 11:52:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1308851 lines=2904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2892 |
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
| `chromeBrowserPssKb` | {'int': 2892} |
| `chromeGpuPssKb` | {'int': 2892} |
| `chromeOtherPssKb` | {'int': 2892} |
| `chromeProcesses` | {'int': 2892} |
| `chromeProfiles` | {'int': 2892} |
| `chromeRendererMaxPssKb` | {'int': 2892} |
| `chromeRendererPssKb` | {'int': 2892} |
| `chromeRenderers` | {'int': 2892} |
| `chromeTabs` | {'int': 2892} |
| `chromeTabsProbedProfiles` | {'int': 2892} |
| `chromeUtilityPssKb` | {'int': 2892} |
| `desktopPssKb` | {'int': 2892} |
| `hostPssKb` | {'int': 2892} |
| `kind` | {'str': 2892} |
| `memAvailableKb` | {'int': 2892} |
| `memTotalKb` | {'int': 2892} |
| `otherPssKb` | {'int': 2892} |
| `processes` | {'int': 2892} |
| `pssFallbackProcesses` | {'int': 2892} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
