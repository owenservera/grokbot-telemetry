# sandbox_telemetry_parse — 2026-12-03 22:31:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=617757 lines=1374
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1364 |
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
| `chromeBrowserPssKb` | {'int': 1364} |
| `chromeGpuPssKb` | {'int': 1364} |
| `chromeOtherPssKb` | {'int': 1364} |
| `chromeProcesses` | {'int': 1364} |
| `chromeProfiles` | {'int': 1364} |
| `chromeRendererMaxPssKb` | {'int': 1364} |
| `chromeRendererPssKb` | {'int': 1364} |
| `chromeRenderers` | {'int': 1364} |
| `chromeTabs` | {'int': 1364} |
| `chromeTabsProbedProfiles` | {'int': 1364} |
| `chromeUtilityPssKb` | {'int': 1364} |
| `desktopPssKb` | {'int': 1364} |
| `hostPssKb` | {'int': 1364} |
| `kind` | {'str': 1364} |
| `memAvailableKb` | {'int': 1364} |
| `memTotalKb` | {'int': 1364} |
| `otherPssKb` | {'int': 1364} |
| `processes` | {'int': 1364} |
| `pssFallbackProcesses` | {'int': 1364} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
