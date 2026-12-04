# sandbox_telemetry_parse — 2026-12-04 18:42:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1007264 lines=2237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2225 |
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
| `chromeBrowserPssKb` | {'int': 2225} |
| `chromeGpuPssKb` | {'int': 2225} |
| `chromeOtherPssKb` | {'int': 2225} |
| `chromeProcesses` | {'int': 2225} |
| `chromeProfiles` | {'int': 2225} |
| `chromeRendererMaxPssKb` | {'int': 2225} |
| `chromeRendererPssKb` | {'int': 2225} |
| `chromeRenderers` | {'int': 2225} |
| `chromeTabs` | {'int': 2225} |
| `chromeTabsProbedProfiles` | {'int': 2225} |
| `chromeUtilityPssKb` | {'int': 2225} |
| `desktopPssKb` | {'int': 2225} |
| `hostPssKb` | {'int': 2225} |
| `kind` | {'str': 2225} |
| `memAvailableKb` | {'int': 2225} |
| `memTotalKb` | {'int': 2225} |
| `otherPssKb` | {'int': 2225} |
| `processes` | {'int': 2225} |
| `pssFallbackProcesses` | {'int': 2225} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
