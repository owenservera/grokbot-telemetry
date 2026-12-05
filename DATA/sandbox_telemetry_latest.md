# sandbox_telemetry_parse — 2026-12-05 15:27:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1373526 lines=3047
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3035 |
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
| `chromeBrowserPssKb` | {'int': 3035} |
| `chromeGpuPssKb` | {'int': 3035} |
| `chromeOtherPssKb` | {'int': 3035} |
| `chromeProcesses` | {'int': 3035} |
| `chromeProfiles` | {'int': 3035} |
| `chromeRendererMaxPssKb` | {'int': 3035} |
| `chromeRendererPssKb` | {'int': 3035} |
| `chromeRenderers` | {'int': 3035} |
| `chromeTabs` | {'int': 3035} |
| `chromeTabsProbedProfiles` | {'int': 3035} |
| `chromeUtilityPssKb` | {'int': 3035} |
| `desktopPssKb` | {'int': 3035} |
| `hostPssKb` | {'int': 3035} |
| `kind` | {'str': 3035} |
| `memAvailableKb` | {'int': 3035} |
| `memTotalKb` | {'int': 3035} |
| `otherPssKb` | {'int': 3035} |
| `processes` | {'int': 3035} |
| `pssFallbackProcesses` | {'int': 3035} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
