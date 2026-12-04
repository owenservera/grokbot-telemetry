# sandbox_telemetry_parse — 2026-12-04 01:20:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=668852 lines=1487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1477 |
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
| `chromeBrowserPssKb` | {'int': 1477} |
| `chromeGpuPssKb` | {'int': 1477} |
| `chromeOtherPssKb` | {'int': 1477} |
| `chromeProcesses` | {'int': 1477} |
| `chromeProfiles` | {'int': 1477} |
| `chromeRendererMaxPssKb` | {'int': 1477} |
| `chromeRendererPssKb` | {'int': 1477} |
| `chromeRenderers` | {'int': 1477} |
| `chromeTabs` | {'int': 1477} |
| `chromeTabsProbedProfiles` | {'int': 1477} |
| `chromeUtilityPssKb` | {'int': 1477} |
| `desktopPssKb` | {'int': 1477} |
| `hostPssKb` | {'int': 1477} |
| `kind` | {'str': 1477} |
| `memAvailableKb` | {'int': 1477} |
| `memTotalKb` | {'int': 1477} |
| `otherPssKb` | {'int': 1477} |
| `processes` | {'int': 1477} |
| `pssFallbackProcesses` | {'int': 1477} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
