# sandbox_telemetry_parse — 2026-12-05 23:06:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1514629 lines=3359
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3347 |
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
| `chromeBrowserPssKb` | {'int': 3347} |
| `chromeGpuPssKb` | {'int': 3347} |
| `chromeOtherPssKb` | {'int': 3347} |
| `chromeProcesses` | {'int': 3347} |
| `chromeProfiles` | {'int': 3347} |
| `chromeRendererMaxPssKb` | {'int': 3347} |
| `chromeRendererPssKb` | {'int': 3347} |
| `chromeRenderers` | {'int': 3347} |
| `chromeTabs` | {'int': 3347} |
| `chromeTabsProbedProfiles` | {'int': 3347} |
| `chromeUtilityPssKb` | {'int': 3347} |
| `desktopPssKb` | {'int': 3347} |
| `hostPssKb` | {'int': 3347} |
| `kind` | {'str': 3347} |
| `memAvailableKb` | {'int': 3347} |
| `memTotalKb` | {'int': 3347} |
| `otherPssKb` | {'int': 3347} |
| `processes` | {'int': 3347} |
| `pssFallbackProcesses` | {'int': 3347} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
