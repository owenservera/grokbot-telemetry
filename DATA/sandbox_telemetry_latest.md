# sandbox_telemetry_parse — 2026-12-09 13:16:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3236639 lines=7166
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7152 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 7152} |
| `chromeGpuPssKb` | {'int': 7152} |
| `chromeOtherPssKb` | {'int': 7152} |
| `chromeProcesses` | {'int': 7152} |
| `chromeProfiles` | {'int': 7152} |
| `chromeRendererMaxPssKb` | {'int': 7152} |
| `chromeRendererPssKb` | {'int': 7152} |
| `chromeRenderers` | {'int': 7152} |
| `chromeTabs` | {'int': 7152} |
| `chromeTabsProbedProfiles` | {'int': 7152} |
| `chromeUtilityPssKb` | {'int': 7152} |
| `desktopPssKb` | {'int': 7152} |
| `hostPssKb` | {'int': 7152} |
| `kind` | {'str': 7152} |
| `memAvailableKb` | {'int': 7152} |
| `memTotalKb` | {'int': 7152} |
| `otherPssKb` | {'int': 7152} |
| `processes` | {'int': 7152} |
| `pssFallbackProcesses` | {'int': 7152} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
