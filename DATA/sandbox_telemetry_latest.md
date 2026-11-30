# sandbox_telemetry_parse — 2026-11-30 10:13:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1812326 lines=4012
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4004 |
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
| `chromeBrowserPssKb` | {'int': 4004} |
| `chromeGpuPssKb` | {'int': 4004} |
| `chromeOtherPssKb` | {'int': 4004} |
| `chromeProcesses` | {'int': 4004} |
| `chromeProfiles` | {'int': 4004} |
| `chromeRendererMaxPssKb` | {'int': 4004} |
| `chromeRendererPssKb` | {'int': 4004} |
| `chromeRenderers` | {'int': 4004} |
| `chromeTabs` | {'int': 4004} |
| `chromeTabsProbedProfiles` | {'int': 4004} |
| `chromeUtilityPssKb` | {'int': 4004} |
| `desktopPssKb` | {'int': 4004} |
| `hostPssKb` | {'int': 4004} |
| `kind` | {'str': 4004} |
| `memAvailableKb` | {'int': 4004} |
| `memTotalKb` | {'int': 4004} |
| `otherPssKb` | {'int': 4004} |
| `processes` | {'int': 4004} |
| `pssFallbackProcesses` | {'int': 4004} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
