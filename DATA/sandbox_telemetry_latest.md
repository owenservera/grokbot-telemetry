# sandbox_telemetry_parse — 2026-12-06 04:32:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1622266 lines=3597
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3585 |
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
| `chromeBrowserPssKb` | {'int': 3585} |
| `chromeGpuPssKb` | {'int': 3585} |
| `chromeOtherPssKb` | {'int': 3585} |
| `chromeProcesses` | {'int': 3585} |
| `chromeProfiles` | {'int': 3585} |
| `chromeRendererMaxPssKb` | {'int': 3585} |
| `chromeRendererPssKb` | {'int': 3585} |
| `chromeRenderers` | {'int': 3585} |
| `chromeTabs` | {'int': 3585} |
| `chromeTabsProbedProfiles` | {'int': 3585} |
| `chromeUtilityPssKb` | {'int': 3585} |
| `desktopPssKb` | {'int': 3585} |
| `hostPssKb` | {'int': 3585} |
| `kind` | {'str': 3585} |
| `memAvailableKb` | {'int': 3585} |
| `memTotalKb` | {'int': 3585} |
| `otherPssKb` | {'int': 3585} |
| `processes` | {'int': 3585} |
| `pssFallbackProcesses` | {'int': 3585} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
