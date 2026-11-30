# sandbox_telemetry_parse — 2026-11-30 09:50:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1804187 lines=3994
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3986 |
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
| `chromeBrowserPssKb` | {'int': 3986} |
| `chromeGpuPssKb` | {'int': 3986} |
| `chromeOtherPssKb` | {'int': 3986} |
| `chromeProcesses` | {'int': 3986} |
| `chromeProfiles` | {'int': 3986} |
| `chromeRendererMaxPssKb` | {'int': 3986} |
| `chromeRendererPssKb` | {'int': 3986} |
| `chromeRenderers` | {'int': 3986} |
| `chromeTabs` | {'int': 3986} |
| `chromeTabsProbedProfiles` | {'int': 3986} |
| `chromeUtilityPssKb` | {'int': 3986} |
| `desktopPssKb` | {'int': 3986} |
| `hostPssKb` | {'int': 3986} |
| `kind` | {'str': 3986} |
| `memAvailableKb` | {'int': 3986} |
| `memTotalKb` | {'int': 3986} |
| `otherPssKb` | {'int': 3986} |
| `processes` | {'int': 3986} |
| `pssFallbackProcesses` | {'int': 3986} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
