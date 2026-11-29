# sandbox_telemetry_parse — 2026-11-29 11:24:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1365718 lines=3025
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3017 |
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
| `chromeBrowserPssKb` | {'int': 3017} |
| `chromeGpuPssKb` | {'int': 3017} |
| `chromeOtherPssKb` | {'int': 3017} |
| `chromeProcesses` | {'int': 3017} |
| `chromeProfiles` | {'int': 3017} |
| `chromeRendererMaxPssKb` | {'int': 3017} |
| `chromeRendererPssKb` | {'int': 3017} |
| `chromeRenderers` | {'int': 3017} |
| `chromeTabs` | {'int': 3017} |
| `chromeTabsProbedProfiles` | {'int': 3017} |
| `chromeUtilityPssKb` | {'int': 3017} |
| `desktopPssKb` | {'int': 3017} |
| `hostPssKb` | {'int': 3017} |
| `kind` | {'str': 3017} |
| `memAvailableKb` | {'int': 3017} |
| `memTotalKb` | {'int': 3017} |
| `otherPssKb` | {'int': 3017} |
| `processes` | {'int': 3017} |
| `pssFallbackProcesses` | {'int': 3017} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
