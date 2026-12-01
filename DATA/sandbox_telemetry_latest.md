# sandbox_telemetry_parse — 2026-12-01 05:51:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2189598 lines=4846
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4838 |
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
| `chromeBrowserPssKb` | {'int': 4838} |
| `chromeGpuPssKb` | {'int': 4838} |
| `chromeOtherPssKb` | {'int': 4838} |
| `chromeProcesses` | {'int': 4838} |
| `chromeProfiles` | {'int': 4838} |
| `chromeRendererMaxPssKb` | {'int': 4838} |
| `chromeRendererPssKb` | {'int': 4838} |
| `chromeRenderers` | {'int': 4838} |
| `chromeTabs` | {'int': 4838} |
| `chromeTabsProbedProfiles` | {'int': 4838} |
| `chromeUtilityPssKb` | {'int': 4838} |
| `desktopPssKb` | {'int': 4838} |
| `hostPssKb` | {'int': 4838} |
| `kind` | {'str': 4838} |
| `memAvailableKb` | {'int': 4838} |
| `memTotalKb` | {'int': 4838} |
| `otherPssKb` | {'int': 4838} |
| `processes` | {'int': 4838} |
| `pssFallbackProcesses` | {'int': 4838} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
