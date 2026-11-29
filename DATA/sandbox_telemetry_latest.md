# sandbox_telemetry_parse — 2026-11-29 18:32:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1510559 lines=3345
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3337 |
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
| `chromeBrowserPssKb` | {'int': 3337} |
| `chromeGpuPssKb` | {'int': 3337} |
| `chromeOtherPssKb` | {'int': 3337} |
| `chromeProcesses` | {'int': 3337} |
| `chromeProfiles` | {'int': 3337} |
| `chromeRendererMaxPssKb` | {'int': 3337} |
| `chromeRendererPssKb` | {'int': 3337} |
| `chromeRenderers` | {'int': 3337} |
| `chromeTabs` | {'int': 3337} |
| `chromeTabsProbedProfiles` | {'int': 3337} |
| `chromeUtilityPssKb` | {'int': 3337} |
| `desktopPssKb` | {'int': 3337} |
| `hostPssKb` | {'int': 3337} |
| `kind` | {'str': 3337} |
| `memAvailableKb` | {'int': 3337} |
| `memTotalKb` | {'int': 3337} |
| `otherPssKb` | {'int': 3337} |
| `processes` | {'int': 3337} |
| `pssFallbackProcesses` | {'int': 3337} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
