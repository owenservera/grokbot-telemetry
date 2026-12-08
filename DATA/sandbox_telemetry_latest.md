# sandbox_telemetry_parse — 2026-12-08 17:26:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2848596 lines=6308
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6294 |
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
| `chromeBrowserPssKb` | {'int': 6294} |
| `chromeGpuPssKb` | {'int': 6294} |
| `chromeOtherPssKb` | {'int': 6294} |
| `chromeProcesses` | {'int': 6294} |
| `chromeProfiles` | {'int': 6294} |
| `chromeRendererMaxPssKb` | {'int': 6294} |
| `chromeRendererPssKb` | {'int': 6294} |
| `chromeRenderers` | {'int': 6294} |
| `chromeTabs` | {'int': 6294} |
| `chromeTabsProbedProfiles` | {'int': 6294} |
| `chromeUtilityPssKb` | {'int': 6294} |
| `desktopPssKb` | {'int': 6294} |
| `hostPssKb` | {'int': 6294} |
| `kind` | {'str': 6294} |
| `memAvailableKb` | {'int': 6294} |
| `memTotalKb` | {'int': 6294} |
| `otherPssKb` | {'int': 6294} |
| `processes` | {'int': 6294} |
| `pssFallbackProcesses` | {'int': 6294} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
