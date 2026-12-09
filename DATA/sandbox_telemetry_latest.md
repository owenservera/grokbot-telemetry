# sandbox_telemetry_parse — 2026-12-09 04:17:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3057115 lines=6769
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6755 |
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
| `chromeBrowserPssKb` | {'int': 6755} |
| `chromeGpuPssKb` | {'int': 6755} |
| `chromeOtherPssKb` | {'int': 6755} |
| `chromeProcesses` | {'int': 6755} |
| `chromeProfiles` | {'int': 6755} |
| `chromeRendererMaxPssKb` | {'int': 6755} |
| `chromeRendererPssKb` | {'int': 6755} |
| `chromeRenderers` | {'int': 6755} |
| `chromeTabs` | {'int': 6755} |
| `chromeTabsProbedProfiles` | {'int': 6755} |
| `chromeUtilityPssKb` | {'int': 6755} |
| `desktopPssKb` | {'int': 6755} |
| `hostPssKb` | {'int': 6755} |
| `kind` | {'str': 6755} |
| `memAvailableKb` | {'int': 6755} |
| `memTotalKb` | {'int': 6755} |
| `otherPssKb` | {'int': 6755} |
| `processes` | {'int': 6755} |
| `pssFallbackProcesses` | {'int': 6755} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
