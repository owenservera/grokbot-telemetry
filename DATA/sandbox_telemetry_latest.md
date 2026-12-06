# sandbox_telemetry_parse — 2026-12-06 03:57:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1607779 lines=3565
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3553 |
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
| `chromeBrowserPssKb` | {'int': 3553} |
| `chromeGpuPssKb` | {'int': 3553} |
| `chromeOtherPssKb` | {'int': 3553} |
| `chromeProcesses` | {'int': 3553} |
| `chromeProfiles` | {'int': 3553} |
| `chromeRendererMaxPssKb` | {'int': 3553} |
| `chromeRendererPssKb` | {'int': 3553} |
| `chromeRenderers` | {'int': 3553} |
| `chromeTabs` | {'int': 3553} |
| `chromeTabsProbedProfiles` | {'int': 3553} |
| `chromeUtilityPssKb` | {'int': 3553} |
| `desktopPssKb` | {'int': 3553} |
| `hostPssKb` | {'int': 3553} |
| `kind` | {'str': 3553} |
| `memAvailableKb` | {'int': 3553} |
| `memTotalKb` | {'int': 3553} |
| `otherPssKb` | {'int': 3553} |
| `processes` | {'int': 3553} |
| `pssFallbackProcesses` | {'int': 3553} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
