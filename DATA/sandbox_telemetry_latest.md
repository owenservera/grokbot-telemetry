# sandbox_telemetry_parse — 2026-12-08 15:58:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2821722 lines=6247
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6235 |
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
| `chromeBrowserPssKb` | {'int': 6235} |
| `chromeGpuPssKb` | {'int': 6235} |
| `chromeOtherPssKb` | {'int': 6235} |
| `chromeProcesses` | {'int': 6235} |
| `chromeProfiles` | {'int': 6235} |
| `chromeRendererMaxPssKb` | {'int': 6235} |
| `chromeRendererPssKb` | {'int': 6235} |
| `chromeRenderers` | {'int': 6235} |
| `chromeTabs` | {'int': 6235} |
| `chromeTabsProbedProfiles` | {'int': 6235} |
| `chromeUtilityPssKb` | {'int': 6235} |
| `desktopPssKb` | {'int': 6235} |
| `hostPssKb` | {'int': 6235} |
| `kind` | {'str': 6235} |
| `memAvailableKb` | {'int': 6235} |
| `memTotalKb` | {'int': 6235} |
| `otherPssKb` | {'int': 6235} |
| `processes` | {'int': 6235} |
| `pssFallbackProcesses` | {'int': 6235} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
