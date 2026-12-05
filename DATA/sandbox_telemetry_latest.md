# sandbox_telemetry_parse — 2026-12-05 08:15:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1247813 lines=2769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2757 |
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
| `chromeBrowserPssKb` | {'int': 2757} |
| `chromeGpuPssKb` | {'int': 2757} |
| `chromeOtherPssKb` | {'int': 2757} |
| `chromeProcesses` | {'int': 2757} |
| `chromeProfiles` | {'int': 2757} |
| `chromeRendererMaxPssKb` | {'int': 2757} |
| `chromeRendererPssKb` | {'int': 2757} |
| `chromeRenderers` | {'int': 2757} |
| `chromeTabs` | {'int': 2757} |
| `chromeTabsProbedProfiles` | {'int': 2757} |
| `chromeUtilityPssKb` | {'int': 2757} |
| `desktopPssKb` | {'int': 2757} |
| `hostPssKb` | {'int': 2757} |
| `kind` | {'str': 2757} |
| `memAvailableKb` | {'int': 2757} |
| `memTotalKb` | {'int': 2757} |
| `otherPssKb` | {'int': 2757} |
| `processes` | {'int': 2757} |
| `pssFallbackProcesses` | {'int': 2757} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
