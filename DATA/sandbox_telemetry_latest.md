# sandbox_telemetry_parse — 2026-11-30 17:24:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1961210 lines=4341
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4333 |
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
| `chromeBrowserPssKb` | {'int': 4333} |
| `chromeGpuPssKb` | {'int': 4333} |
| `chromeOtherPssKb` | {'int': 4333} |
| `chromeProcesses` | {'int': 4333} |
| `chromeProfiles` | {'int': 4333} |
| `chromeRendererMaxPssKb` | {'int': 4333} |
| `chromeRendererPssKb` | {'int': 4333} |
| `chromeRenderers` | {'int': 4333} |
| `chromeTabs` | {'int': 4333} |
| `chromeTabsProbedProfiles` | {'int': 4333} |
| `chromeUtilityPssKb` | {'int': 4333} |
| `desktopPssKb` | {'int': 4333} |
| `hostPssKb` | {'int': 4333} |
| `kind` | {'str': 4333} |
| `memAvailableKb` | {'int': 4333} |
| `memTotalKb` | {'int': 4333} |
| `otherPssKb` | {'int': 4333} |
| `processes` | {'int': 4333} |
| `pssFallbackProcesses` | {'int': 4333} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
