# sandbox_telemetry_parse — 2026-12-05 03:18:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1167790 lines=2592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2580 |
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
| `chromeBrowserPssKb` | {'int': 2580} |
| `chromeGpuPssKb` | {'int': 2580} |
| `chromeOtherPssKb` | {'int': 2580} |
| `chromeProcesses` | {'int': 2580} |
| `chromeProfiles` | {'int': 2580} |
| `chromeRendererMaxPssKb` | {'int': 2580} |
| `chromeRendererPssKb` | {'int': 2580} |
| `chromeRenderers` | {'int': 2580} |
| `chromeTabs` | {'int': 2580} |
| `chromeTabsProbedProfiles` | {'int': 2580} |
| `chromeUtilityPssKb` | {'int': 2580} |
| `desktopPssKb` | {'int': 2580} |
| `hostPssKb` | {'int': 2580} |
| `kind` | {'str': 2580} |
| `memAvailableKb` | {'int': 2580} |
| `memTotalKb` | {'int': 2580} |
| `otherPssKb` | {'int': 2580} |
| `processes` | {'int': 2580} |
| `pssFallbackProcesses` | {'int': 2580} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
