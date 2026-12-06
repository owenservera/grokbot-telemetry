# sandbox_telemetry_parse — 2026-12-06 08:31:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1687372 lines=3741
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3729 |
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
| `chromeBrowserPssKb` | {'int': 3729} |
| `chromeGpuPssKb` | {'int': 3729} |
| `chromeOtherPssKb` | {'int': 3729} |
| `chromeProcesses` | {'int': 3729} |
| `chromeProfiles` | {'int': 3729} |
| `chromeRendererMaxPssKb` | {'int': 3729} |
| `chromeRendererPssKb` | {'int': 3729} |
| `chromeRenderers` | {'int': 3729} |
| `chromeTabs` | {'int': 3729} |
| `chromeTabsProbedProfiles` | {'int': 3729} |
| `chromeUtilityPssKb` | {'int': 3729} |
| `desktopPssKb` | {'int': 3729} |
| `hostPssKb` | {'int': 3729} |
| `kind` | {'str': 3729} |
| `memAvailableKb` | {'int': 3729} |
| `memTotalKb` | {'int': 3729} |
| `otherPssKb` | {'int': 3729} |
| `processes` | {'int': 3729} |
| `pssFallbackProcesses` | {'int': 3729} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
