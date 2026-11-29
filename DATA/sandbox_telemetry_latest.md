# sandbox_telemetry_parse — 2026-11-29 03:22:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1191549 lines=2640
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2632 |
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
| `chromeBrowserPssKb` | {'int': 2632} |
| `chromeGpuPssKb` | {'int': 2632} |
| `chromeOtherPssKb` | {'int': 2632} |
| `chromeProcesses` | {'int': 2632} |
| `chromeProfiles` | {'int': 2632} |
| `chromeRendererMaxPssKb` | {'int': 2632} |
| `chromeRendererPssKb` | {'int': 2632} |
| `chromeRenderers` | {'int': 2632} |
| `chromeTabs` | {'int': 2632} |
| `chromeTabsProbedProfiles` | {'int': 2632} |
| `chromeUtilityPssKb` | {'int': 2632} |
| `desktopPssKb` | {'int': 2632} |
| `hostPssKb` | {'int': 2632} |
| `kind` | {'str': 2632} |
| `memAvailableKb` | {'int': 2632} |
| `memTotalKb` | {'int': 2632} |
| `otherPssKb` | {'int': 2632} |
| `processes` | {'int': 2632} |
| `pssFallbackProcesses` | {'int': 2632} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
