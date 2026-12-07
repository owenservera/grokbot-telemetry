# sandbox_telemetry_parse — 2026-12-07 02:05:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2037167 lines=4514
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4502 |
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
| `chromeBrowserPssKb` | {'int': 4502} |
| `chromeGpuPssKb` | {'int': 4502} |
| `chromeOtherPssKb` | {'int': 4502} |
| `chromeProcesses` | {'int': 4502} |
| `chromeProfiles` | {'int': 4502} |
| `chromeRendererMaxPssKb` | {'int': 4502} |
| `chromeRendererPssKb` | {'int': 4502} |
| `chromeRenderers` | {'int': 4502} |
| `chromeTabs` | {'int': 4502} |
| `chromeTabsProbedProfiles` | {'int': 4502} |
| `chromeUtilityPssKb` | {'int': 4502} |
| `desktopPssKb` | {'int': 4502} |
| `hostPssKb` | {'int': 4502} |
| `kind` | {'str': 4502} |
| `memAvailableKb` | {'int': 4502} |
| `memTotalKb` | {'int': 4502} |
| `otherPssKb` | {'int': 4502} |
| `processes` | {'int': 4502} |
| `pssFallbackProcesses` | {'int': 4502} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
