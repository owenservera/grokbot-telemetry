# sandbox_telemetry_parse — 2026-12-07 06:40:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2125905 lines=4710
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4698 |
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
| `chromeBrowserPssKb` | {'int': 4698} |
| `chromeGpuPssKb` | {'int': 4698} |
| `chromeOtherPssKb` | {'int': 4698} |
| `chromeProcesses` | {'int': 4698} |
| `chromeProfiles` | {'int': 4698} |
| `chromeRendererMaxPssKb` | {'int': 4698} |
| `chromeRendererPssKb` | {'int': 4698} |
| `chromeRenderers` | {'int': 4698} |
| `chromeTabs` | {'int': 4698} |
| `chromeTabsProbedProfiles` | {'int': 4698} |
| `chromeUtilityPssKb` | {'int': 4698} |
| `desktopPssKb` | {'int': 4698} |
| `hostPssKb` | {'int': 4698} |
| `kind` | {'str': 4698} |
| `memAvailableKb` | {'int': 4698} |
| `memTotalKb` | {'int': 4698} |
| `otherPssKb` | {'int': 4698} |
| `processes` | {'int': 4698} |
| `pssFallbackProcesses` | {'int': 4698} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
