# sandbox_telemetry_parse — 2026-12-10 08:09:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3620121 lines=8015
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7999 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7999} |
| `chromeGpuPssKb` | {'int': 7999} |
| `chromeOtherPssKb` | {'int': 7999} |
| `chromeProcesses` | {'int': 7999} |
| `chromeProfiles` | {'int': 7999} |
| `chromeRendererMaxPssKb` | {'int': 7999} |
| `chromeRendererPssKb` | {'int': 7999} |
| `chromeRenderers` | {'int': 7999} |
| `chromeTabs` | {'int': 7999} |
| `chromeTabsProbedProfiles` | {'int': 7999} |
| `chromeUtilityPssKb` | {'int': 7999} |
| `desktopPssKb` | {'int': 7999} |
| `hostPssKb` | {'int': 7999} |
| `kind` | {'str': 7999} |
| `memAvailableKb` | {'int': 7999} |
| `memTotalKb` | {'int': 7999} |
| `otherPssKb` | {'int': 7999} |
| `processes` | {'int': 7999} |
| `pssFallbackProcesses` | {'int': 7999} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
