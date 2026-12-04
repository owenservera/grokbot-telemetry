# sandbox_telemetry_parse — 2026-12-04 03:17:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=704585 lines=1566
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1556 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 1556} |
| `chromeGpuPssKb` | {'int': 1556} |
| `chromeOtherPssKb` | {'int': 1556} |
| `chromeProcesses` | {'int': 1556} |
| `chromeProfiles` | {'int': 1556} |
| `chromeRendererMaxPssKb` | {'int': 1556} |
| `chromeRendererPssKb` | {'int': 1556} |
| `chromeRenderers` | {'int': 1556} |
| `chromeTabs` | {'int': 1556} |
| `chromeTabsProbedProfiles` | {'int': 1556} |
| `chromeUtilityPssKb` | {'int': 1556} |
| `desktopPssKb` | {'int': 1556} |
| `hostPssKb` | {'int': 1556} |
| `kind` | {'str': 1556} |
| `memAvailableKb` | {'int': 1556} |
| `memTotalKb` | {'int': 1556} |
| `otherPssKb` | {'int': 1556} |
| `processes` | {'int': 1556} |
| `pssFallbackProcesses` | {'int': 1556} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
