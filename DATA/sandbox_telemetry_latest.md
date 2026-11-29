# sandbox_telemetry_parse — 2026-11-29 18:26:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1508747 lines=3341
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3333 |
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
| `chromeBrowserPssKb` | {'int': 3333} |
| `chromeGpuPssKb` | {'int': 3333} |
| `chromeOtherPssKb` | {'int': 3333} |
| `chromeProcesses` | {'int': 3333} |
| `chromeProfiles` | {'int': 3333} |
| `chromeRendererMaxPssKb` | {'int': 3333} |
| `chromeRendererPssKb` | {'int': 3333} |
| `chromeRenderers` | {'int': 3333} |
| `chromeTabs` | {'int': 3333} |
| `chromeTabsProbedProfiles` | {'int': 3333} |
| `chromeUtilityPssKb` | {'int': 3333} |
| `desktopPssKb` | {'int': 3333} |
| `hostPssKb` | {'int': 3333} |
| `kind` | {'str': 3333} |
| `memAvailableKb` | {'int': 3333} |
| `memTotalKb` | {'int': 3333} |
| `otherPssKb` | {'int': 3333} |
| `processes` | {'int': 3333} |
| `pssFallbackProcesses` | {'int': 3333} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
