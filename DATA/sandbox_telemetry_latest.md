# sandbox_telemetry_parse — 2026-12-09 08:53:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3149358 lines=6973
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6959 |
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
| `chromeBrowserPssKb` | {'int': 6959} |
| `chromeGpuPssKb` | {'int': 6959} |
| `chromeOtherPssKb` | {'int': 6959} |
| `chromeProcesses` | {'int': 6959} |
| `chromeProfiles` | {'int': 6959} |
| `chromeRendererMaxPssKb` | {'int': 6959} |
| `chromeRendererPssKb` | {'int': 6959} |
| `chromeRenderers` | {'int': 6959} |
| `chromeTabs` | {'int': 6959} |
| `chromeTabsProbedProfiles` | {'int': 6959} |
| `chromeUtilityPssKb` | {'int': 6959} |
| `desktopPssKb` | {'int': 6959} |
| `hostPssKb` | {'int': 6959} |
| `kind` | {'str': 6959} |
| `memAvailableKb` | {'int': 6959} |
| `memTotalKb` | {'int': 6959} |
| `otherPssKb` | {'int': 6959} |
| `processes` | {'int': 6959} |
| `pssFallbackProcesses` | {'int': 6959} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
