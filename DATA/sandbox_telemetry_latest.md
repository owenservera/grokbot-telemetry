# sandbox_telemetry_parse — 2026-12-04 21:44:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1066492 lines=2368
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2356 |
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
| `chromeBrowserPssKb` | {'int': 2356} |
| `chromeGpuPssKb` | {'int': 2356} |
| `chromeOtherPssKb` | {'int': 2356} |
| `chromeProcesses` | {'int': 2356} |
| `chromeProfiles` | {'int': 2356} |
| `chromeRendererMaxPssKb` | {'int': 2356} |
| `chromeRendererPssKb` | {'int': 2356} |
| `chromeRenderers` | {'int': 2356} |
| `chromeTabs` | {'int': 2356} |
| `chromeTabsProbedProfiles` | {'int': 2356} |
| `chromeUtilityPssKb` | {'int': 2356} |
| `desktopPssKb` | {'int': 2356} |
| `hostPssKb` | {'int': 2356} |
| `kind` | {'str': 2356} |
| `memAvailableKb` | {'int': 2356} |
| `memTotalKb` | {'int': 2356} |
| `otherPssKb` | {'int': 2356} |
| `processes` | {'int': 2356} |
| `pssFallbackProcesses` | {'int': 2356} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
