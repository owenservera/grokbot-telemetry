# sandbox_telemetry_parse — 2026-12-08 14:14:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2787339 lines=6171
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6159 |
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
| `chromeBrowserPssKb` | {'int': 6159} |
| `chromeGpuPssKb` | {'int': 6159} |
| `chromeOtherPssKb` | {'int': 6159} |
| `chromeProcesses` | {'int': 6159} |
| `chromeProfiles` | {'int': 6159} |
| `chromeRendererMaxPssKb` | {'int': 6159} |
| `chromeRendererPssKb` | {'int': 6159} |
| `chromeRenderers` | {'int': 6159} |
| `chromeTabs` | {'int': 6159} |
| `chromeTabsProbedProfiles` | {'int': 6159} |
| `chromeUtilityPssKb` | {'int': 6159} |
| `desktopPssKb` | {'int': 6159} |
| `hostPssKb` | {'int': 6159} |
| `kind` | {'str': 6159} |
| `memAvailableKb` | {'int': 6159} |
| `memTotalKb` | {'int': 6159} |
| `otherPssKb` | {'int': 6159} |
| `processes` | {'int': 6159} |
| `pssFallbackProcesses` | {'int': 6159} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
