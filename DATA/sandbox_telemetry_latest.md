# sandbox_telemetry_parse — 2026-12-08 12:29:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2755240 lines=6100
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6088 |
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
| `chromeBrowserPssKb` | {'int': 6088} |
| `chromeGpuPssKb` | {'int': 6088} |
| `chromeOtherPssKb` | {'int': 6088} |
| `chromeProcesses` | {'int': 6088} |
| `chromeProfiles` | {'int': 6088} |
| `chromeRendererMaxPssKb` | {'int': 6088} |
| `chromeRendererPssKb` | {'int': 6088} |
| `chromeRenderers` | {'int': 6088} |
| `chromeTabs` | {'int': 6088} |
| `chromeTabsProbedProfiles` | {'int': 6088} |
| `chromeUtilityPssKb` | {'int': 6088} |
| `desktopPssKb` | {'int': 6088} |
| `hostPssKb` | {'int': 6088} |
| `kind` | {'str': 6088} |
| `memAvailableKb` | {'int': 6088} |
| `memTotalKb` | {'int': 6088} |
| `otherPssKb` | {'int': 6088} |
| `processes` | {'int': 6088} |
| `pssFallbackProcesses` | {'int': 6088} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
