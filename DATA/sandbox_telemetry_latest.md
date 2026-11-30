# sandbox_telemetry_parse — 2026-11-30 22:52:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2058009 lines=4555
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4547 |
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
| `chromeBrowserPssKb` | {'int': 4547} |
| `chromeGpuPssKb` | {'int': 4547} |
| `chromeOtherPssKb` | {'int': 4547} |
| `chromeProcesses` | {'int': 4547} |
| `chromeProfiles` | {'int': 4547} |
| `chromeRendererMaxPssKb` | {'int': 4547} |
| `chromeRendererPssKb` | {'int': 4547} |
| `chromeRenderers` | {'int': 4547} |
| `chromeTabs` | {'int': 4547} |
| `chromeTabsProbedProfiles` | {'int': 4547} |
| `chromeUtilityPssKb` | {'int': 4547} |
| `desktopPssKb` | {'int': 4547} |
| `hostPssKb` | {'int': 4547} |
| `kind` | {'str': 4547} |
| `memAvailableKb` | {'int': 4547} |
| `memTotalKb` | {'int': 4547} |
| `otherPssKb` | {'int': 4547} |
| `processes` | {'int': 4547} |
| `pssFallbackProcesses` | {'int': 4547} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
