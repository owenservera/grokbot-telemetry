# sandbox_telemetry_parse — 2026-12-10 22:32:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3911938 lines=8661
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8643 |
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
| `chromeBrowserPssKb` | {'int': 8643} |
| `chromeGpuPssKb` | {'int': 8643} |
| `chromeOtherPssKb` | {'int': 8643} |
| `chromeProcesses` | {'int': 8643} |
| `chromeProfiles` | {'int': 8643} |
| `chromeRendererMaxPssKb` | {'int': 8643} |
| `chromeRendererPssKb` | {'int': 8643} |
| `chromeRenderers` | {'int': 8643} |
| `chromeTabs` | {'int': 8643} |
| `chromeTabsProbedProfiles` | {'int': 8643} |
| `chromeUtilityPssKb` | {'int': 8643} |
| `desktopPssKb` | {'int': 8643} |
| `hostPssKb` | {'int': 8643} |
| `kind` | {'str': 8643} |
| `memAvailableKb` | {'int': 8643} |
| `memTotalKb` | {'int': 8643} |
| `otherPssKb` | {'int': 8643} |
| `processes` | {'int': 8643} |
| `pssFallbackProcesses` | {'int': 8643} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
