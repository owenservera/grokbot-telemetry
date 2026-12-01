# sandbox_telemetry_parse — 2026-12-01 03:47:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2154332 lines=4768
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4760 |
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
| `chromeBrowserPssKb` | {'int': 4760} |
| `chromeGpuPssKb` | {'int': 4760} |
| `chromeOtherPssKb` | {'int': 4760} |
| `chromeProcesses` | {'int': 4760} |
| `chromeProfiles` | {'int': 4760} |
| `chromeRendererMaxPssKb` | {'int': 4760} |
| `chromeRendererPssKb` | {'int': 4760} |
| `chromeRenderers` | {'int': 4760} |
| `chromeTabs` | {'int': 4760} |
| `chromeTabsProbedProfiles` | {'int': 4760} |
| `chromeUtilityPssKb` | {'int': 4760} |
| `desktopPssKb` | {'int': 4760} |
| `hostPssKb` | {'int': 4760} |
| `kind` | {'str': 4760} |
| `memAvailableKb` | {'int': 4760} |
| `memTotalKb` | {'int': 4760} |
| `otherPssKb` | {'int': 4760} |
| `processes` | {'int': 4760} |
| `pssFallbackProcesses` | {'int': 4760} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
