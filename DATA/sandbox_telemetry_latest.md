# sandbox_telemetry_parse — 2026-12-04 20:08:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1034398 lines=2297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2285 |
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
| `chromeBrowserPssKb` | {'int': 2285} |
| `chromeGpuPssKb` | {'int': 2285} |
| `chromeOtherPssKb` | {'int': 2285} |
| `chromeProcesses` | {'int': 2285} |
| `chromeProfiles` | {'int': 2285} |
| `chromeRendererMaxPssKb` | {'int': 2285} |
| `chromeRendererPssKb` | {'int': 2285} |
| `chromeRenderers` | {'int': 2285} |
| `chromeTabs` | {'int': 2285} |
| `chromeTabsProbedProfiles` | {'int': 2285} |
| `chromeUtilityPssKb` | {'int': 2285} |
| `desktopPssKb` | {'int': 2285} |
| `hostPssKb` | {'int': 2285} |
| `kind` | {'str': 2285} |
| `memAvailableKb` | {'int': 2285} |
| `memTotalKb` | {'int': 2285} |
| `otherPssKb` | {'int': 2285} |
| `processes` | {'int': 2285} |
| `pssFallbackProcesses` | {'int': 2285} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
