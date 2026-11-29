# sandbox_telemetry_parse — 2026-11-29 21:34:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1569858 lines=3476
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3468 |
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
| `chromeBrowserPssKb` | {'int': 3468} |
| `chromeGpuPssKb` | {'int': 3468} |
| `chromeOtherPssKb` | {'int': 3468} |
| `chromeProcesses` | {'int': 3468} |
| `chromeProfiles` | {'int': 3468} |
| `chromeRendererMaxPssKb` | {'int': 3468} |
| `chromeRendererPssKb` | {'int': 3468} |
| `chromeRenderers` | {'int': 3468} |
| `chromeTabs` | {'int': 3468} |
| `chromeTabsProbedProfiles` | {'int': 3468} |
| `chromeUtilityPssKb` | {'int': 3468} |
| `desktopPssKb` | {'int': 3468} |
| `hostPssKb` | {'int': 3468} |
| `kind` | {'str': 3468} |
| `memAvailableKb` | {'int': 3468} |
| `memTotalKb` | {'int': 3468} |
| `otherPssKb` | {'int': 3468} |
| `processes` | {'int': 3468} |
| `pssFallbackProcesses` | {'int': 3468} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
