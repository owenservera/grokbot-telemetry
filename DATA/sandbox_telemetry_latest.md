# sandbox_telemetry_parse — 2026-12-04 23:04:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1090473 lines=2421
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2409 |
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
| `chromeBrowserPssKb` | {'int': 2409} |
| `chromeGpuPssKb` | {'int': 2409} |
| `chromeOtherPssKb` | {'int': 2409} |
| `chromeProcesses` | {'int': 2409} |
| `chromeProfiles` | {'int': 2409} |
| `chromeRendererMaxPssKb` | {'int': 2409} |
| `chromeRendererPssKb` | {'int': 2409} |
| `chromeRenderers` | {'int': 2409} |
| `chromeTabs` | {'int': 2409} |
| `chromeTabsProbedProfiles` | {'int': 2409} |
| `chromeUtilityPssKb` | {'int': 2409} |
| `desktopPssKb` | {'int': 2409} |
| `hostPssKb` | {'int': 2409} |
| `kind` | {'str': 2409} |
| `memAvailableKb` | {'int': 2409} |
| `memTotalKb` | {'int': 2409} |
| `otherPssKb` | {'int': 2409} |
| `processes` | {'int': 2409} |
| `pssFallbackProcesses` | {'int': 2409} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
