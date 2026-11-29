# sandbox_telemetry_parse — 2026-11-29 19:25:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1527770 lines=3383
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3375 |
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
| `chromeBrowserPssKb` | {'int': 3375} |
| `chromeGpuPssKb` | {'int': 3375} |
| `chromeOtherPssKb` | {'int': 3375} |
| `chromeProcesses` | {'int': 3375} |
| `chromeProfiles` | {'int': 3375} |
| `chromeRendererMaxPssKb` | {'int': 3375} |
| `chromeRendererPssKb` | {'int': 3375} |
| `chromeRenderers` | {'int': 3375} |
| `chromeTabs` | {'int': 3375} |
| `chromeTabsProbedProfiles` | {'int': 3375} |
| `chromeUtilityPssKb` | {'int': 3375} |
| `desktopPssKb` | {'int': 3375} |
| `hostPssKb` | {'int': 3375} |
| `kind` | {'str': 3375} |
| `memAvailableKb` | {'int': 3375} |
| `memTotalKb` | {'int': 3375} |
| `otherPssKb` | {'int': 3375} |
| `processes` | {'int': 3375} |
| `pssFallbackProcesses` | {'int': 3375} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
