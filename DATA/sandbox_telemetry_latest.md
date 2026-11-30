# sandbox_telemetry_parse — 2026-11-30 08:12:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1772524 lines=3924
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3916 |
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
| `chromeBrowserPssKb` | {'int': 3916} |
| `chromeGpuPssKb` | {'int': 3916} |
| `chromeOtherPssKb` | {'int': 3916} |
| `chromeProcesses` | {'int': 3916} |
| `chromeProfiles` | {'int': 3916} |
| `chromeRendererMaxPssKb` | {'int': 3916} |
| `chromeRendererPssKb` | {'int': 3916} |
| `chromeRenderers` | {'int': 3916} |
| `chromeTabs` | {'int': 3916} |
| `chromeTabsProbedProfiles` | {'int': 3916} |
| `chromeUtilityPssKb` | {'int': 3916} |
| `desktopPssKb` | {'int': 3916} |
| `hostPssKb` | {'int': 3916} |
| `kind` | {'str': 3916} |
| `memAvailableKb` | {'int': 3916} |
| `memTotalKb` | {'int': 3916} |
| `otherPssKb` | {'int': 3916} |
| `processes` | {'int': 3916} |
| `pssFallbackProcesses` | {'int': 3916} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
