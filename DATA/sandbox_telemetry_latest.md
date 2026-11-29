# sandbox_telemetry_parse — 2026-11-29 12:22:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1385618 lines=3069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3061 |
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
| `chromeBrowserPssKb` | {'int': 3061} |
| `chromeGpuPssKb` | {'int': 3061} |
| `chromeOtherPssKb` | {'int': 3061} |
| `chromeProcesses` | {'int': 3061} |
| `chromeProfiles` | {'int': 3061} |
| `chromeRendererMaxPssKb` | {'int': 3061} |
| `chromeRendererPssKb` | {'int': 3061} |
| `chromeRenderers` | {'int': 3061} |
| `chromeTabs` | {'int': 3061} |
| `chromeTabsProbedProfiles` | {'int': 3061} |
| `chromeUtilityPssKb` | {'int': 3061} |
| `desktopPssKb` | {'int': 3061} |
| `hostPssKb` | {'int': 3061} |
| `kind` | {'str': 3061} |
| `memAvailableKb` | {'int': 3061} |
| `memTotalKb` | {'int': 3061} |
| `otherPssKb` | {'int': 3061} |
| `processes` | {'int': 3061} |
| `pssFallbackProcesses` | {'int': 3061} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
