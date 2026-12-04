# sandbox_telemetry_parse — 2026-12-04 21:36:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1063780 lines=2362
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2350 |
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
| `chromeBrowserPssKb` | {'int': 2350} |
| `chromeGpuPssKb` | {'int': 2350} |
| `chromeOtherPssKb` | {'int': 2350} |
| `chromeProcesses` | {'int': 2350} |
| `chromeProfiles` | {'int': 2350} |
| `chromeRendererMaxPssKb` | {'int': 2350} |
| `chromeRendererPssKb` | {'int': 2350} |
| `chromeRenderers` | {'int': 2350} |
| `chromeTabs` | {'int': 2350} |
| `chromeTabsProbedProfiles` | {'int': 2350} |
| `chromeUtilityPssKb` | {'int': 2350} |
| `desktopPssKb` | {'int': 2350} |
| `hostPssKb` | {'int': 2350} |
| `kind` | {'str': 2350} |
| `memAvailableKb` | {'int': 2350} |
| `memTotalKb` | {'int': 2350} |
| `otherPssKb` | {'int': 2350} |
| `processes` | {'int': 2350} |
| `pssFallbackProcesses` | {'int': 2350} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
