# sandbox_telemetry_parse — 2026-12-05 10:01:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1276745 lines=2833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2821 |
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
| `chromeBrowserPssKb` | {'int': 2821} |
| `chromeGpuPssKb` | {'int': 2821} |
| `chromeOtherPssKb` | {'int': 2821} |
| `chromeProcesses` | {'int': 2821} |
| `chromeProfiles` | {'int': 2821} |
| `chromeRendererMaxPssKb` | {'int': 2821} |
| `chromeRendererPssKb` | {'int': 2821} |
| `chromeRenderers` | {'int': 2821} |
| `chromeTabs` | {'int': 2821} |
| `chromeTabsProbedProfiles` | {'int': 2821} |
| `chromeUtilityPssKb` | {'int': 2821} |
| `desktopPssKb` | {'int': 2821} |
| `hostPssKb` | {'int': 2821} |
| `kind` | {'str': 2821} |
| `memAvailableKb` | {'int': 2821} |
| `memTotalKb` | {'int': 2821} |
| `otherPssKb` | {'int': 2821} |
| `processes` | {'int': 2821} |
| `pssFallbackProcesses` | {'int': 2821} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
