# sandbox_telemetry_parse — 2026-12-08 19:52:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2892940 lines=6406
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6392 |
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
| `chromeBrowserPssKb` | {'int': 6392} |
| `chromeGpuPssKb` | {'int': 6392} |
| `chromeOtherPssKb` | {'int': 6392} |
| `chromeProcesses` | {'int': 6392} |
| `chromeProfiles` | {'int': 6392} |
| `chromeRendererMaxPssKb` | {'int': 6392} |
| `chromeRendererPssKb` | {'int': 6392} |
| `chromeRenderers` | {'int': 6392} |
| `chromeTabs` | {'int': 6392} |
| `chromeTabsProbedProfiles` | {'int': 6392} |
| `chromeUtilityPssKb` | {'int': 6392} |
| `desktopPssKb` | {'int': 6392} |
| `hostPssKb` | {'int': 6392} |
| `kind` | {'str': 6392} |
| `memAvailableKb` | {'int': 6392} |
| `memTotalKb` | {'int': 6392} |
| `otherPssKb` | {'int': 6392} |
| `processes` | {'int': 6392} |
| `pssFallbackProcesses` | {'int': 6392} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
