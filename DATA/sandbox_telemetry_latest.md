# sandbox_telemetry_parse — 2026-11-29 20:44:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1553111 lines=3439
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3431 |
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
| `chromeBrowserPssKb` | {'int': 3431} |
| `chromeGpuPssKb` | {'int': 3431} |
| `chromeOtherPssKb` | {'int': 3431} |
| `chromeProcesses` | {'int': 3431} |
| `chromeProfiles` | {'int': 3431} |
| `chromeRendererMaxPssKb` | {'int': 3431} |
| `chromeRendererPssKb` | {'int': 3431} |
| `chromeRenderers` | {'int': 3431} |
| `chromeTabs` | {'int': 3431} |
| `chromeTabsProbedProfiles` | {'int': 3431} |
| `chromeUtilityPssKb` | {'int': 3431} |
| `desktopPssKb` | {'int': 3431} |
| `hostPssKb` | {'int': 3431} |
| `kind` | {'str': 3431} |
| `memAvailableKb` | {'int': 3431} |
| `memTotalKb` | {'int': 3431} |
| `otherPssKb` | {'int': 3431} |
| `processes` | {'int': 3431} |
| `pssFallbackProcesses` | {'int': 3431} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
