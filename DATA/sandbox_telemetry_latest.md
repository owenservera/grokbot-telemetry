# sandbox_telemetry_parse — 2026-12-07 01:38:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2029020 lines=4496
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4484 |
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
| `chromeBrowserPssKb` | {'int': 4484} |
| `chromeGpuPssKb` | {'int': 4484} |
| `chromeOtherPssKb` | {'int': 4484} |
| `chromeProcesses` | {'int': 4484} |
| `chromeProfiles` | {'int': 4484} |
| `chromeRendererMaxPssKb` | {'int': 4484} |
| `chromeRendererPssKb` | {'int': 4484} |
| `chromeRenderers` | {'int': 4484} |
| `chromeTabs` | {'int': 4484} |
| `chromeTabsProbedProfiles` | {'int': 4484} |
| `chromeUtilityPssKb` | {'int': 4484} |
| `desktopPssKb` | {'int': 4484} |
| `hostPssKb` | {'int': 4484} |
| `kind` | {'str': 4484} |
| `memAvailableKb` | {'int': 4484} |
| `memTotalKb` | {'int': 4484} |
| `otherPssKb` | {'int': 4484} |
| `processes` | {'int': 4484} |
| `pssFallbackProcesses` | {'int': 4484} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
