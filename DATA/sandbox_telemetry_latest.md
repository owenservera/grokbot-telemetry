# sandbox_telemetry_parse — 2026-12-01 02:47:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2133973 lines=4723
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4715 |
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
| `chromeBrowserPssKb` | {'int': 4715} |
| `chromeGpuPssKb` | {'int': 4715} |
| `chromeOtherPssKb` | {'int': 4715} |
| `chromeProcesses` | {'int': 4715} |
| `chromeProfiles` | {'int': 4715} |
| `chromeRendererMaxPssKb` | {'int': 4715} |
| `chromeRendererPssKb` | {'int': 4715} |
| `chromeRenderers` | {'int': 4715} |
| `chromeTabs` | {'int': 4715} |
| `chromeTabsProbedProfiles` | {'int': 4715} |
| `chromeUtilityPssKb` | {'int': 4715} |
| `desktopPssKb` | {'int': 4715} |
| `hostPssKb` | {'int': 4715} |
| `kind` | {'str': 4715} |
| `memAvailableKb` | {'int': 4715} |
| `memTotalKb` | {'int': 4715} |
| `otherPssKb` | {'int': 4715} |
| `processes` | {'int': 4715} |
| `pssFallbackProcesses` | {'int': 4715} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
