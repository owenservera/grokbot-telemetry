# sandbox_telemetry_parse — 2026-12-04 16:56:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=969728 lines=2154
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2142 |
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
| `chromeBrowserPssKb` | {'int': 2142} |
| `chromeGpuPssKb` | {'int': 2142} |
| `chromeOtherPssKb` | {'int': 2142} |
| `chromeProcesses` | {'int': 2142} |
| `chromeProfiles` | {'int': 2142} |
| `chromeRendererMaxPssKb` | {'int': 2142} |
| `chromeRendererPssKb` | {'int': 2142} |
| `chromeRenderers` | {'int': 2142} |
| `chromeTabs` | {'int': 2142} |
| `chromeTabsProbedProfiles` | {'int': 2142} |
| `chromeUtilityPssKb` | {'int': 2142} |
| `desktopPssKb` | {'int': 2142} |
| `hostPssKb` | {'int': 2142} |
| `kind` | {'str': 2142} |
| `memAvailableKb` | {'int': 2142} |
| `memTotalKb` | {'int': 2142} |
| `otherPssKb` | {'int': 2142} |
| `processes` | {'int': 2142} |
| `pssFallbackProcesses` | {'int': 2142} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
