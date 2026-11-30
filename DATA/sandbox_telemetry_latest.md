# sandbox_telemetry_parse — 2026-11-30 17:14:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1958042 lines=4334
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4326 |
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
| `chromeBrowserPssKb` | {'int': 4326} |
| `chromeGpuPssKb` | {'int': 4326} |
| `chromeOtherPssKb` | {'int': 4326} |
| `chromeProcesses` | {'int': 4326} |
| `chromeProfiles` | {'int': 4326} |
| `chromeRendererMaxPssKb` | {'int': 4326} |
| `chromeRendererPssKb` | {'int': 4326} |
| `chromeRenderers` | {'int': 4326} |
| `chromeTabs` | {'int': 4326} |
| `chromeTabsProbedProfiles` | {'int': 4326} |
| `chromeUtilityPssKb` | {'int': 4326} |
| `desktopPssKb` | {'int': 4326} |
| `hostPssKb` | {'int': 4326} |
| `kind` | {'str': 4326} |
| `memAvailableKb` | {'int': 4326} |
| `memTotalKb` | {'int': 4326} |
| `otherPssKb` | {'int': 4326} |
| `processes` | {'int': 4326} |
| `pssFallbackProcesses` | {'int': 4326} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
