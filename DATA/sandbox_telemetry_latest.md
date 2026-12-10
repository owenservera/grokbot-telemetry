# sandbox_telemetry_parse — 2026-12-10 18:30:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3829056 lines=8478
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8460 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8460} |
| `chromeGpuPssKb` | {'int': 8460} |
| `chromeOtherPssKb` | {'int': 8460} |
| `chromeProcesses` | {'int': 8460} |
| `chromeProfiles` | {'int': 8460} |
| `chromeRendererMaxPssKb` | {'int': 8460} |
| `chromeRendererPssKb` | {'int': 8460} |
| `chromeRenderers` | {'int': 8460} |
| `chromeTabs` | {'int': 8460} |
| `chromeTabsProbedProfiles` | {'int': 8460} |
| `chromeUtilityPssKb` | {'int': 8460} |
| `desktopPssKb` | {'int': 8460} |
| `hostPssKb` | {'int': 8460} |
| `kind` | {'str': 8460} |
| `memAvailableKb` | {'int': 8460} |
| `memTotalKb` | {'int': 8460} |
| `otherPssKb` | {'int': 8460} |
| `processes` | {'int': 8460} |
| `pssFallbackProcesses` | {'int': 8460} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
