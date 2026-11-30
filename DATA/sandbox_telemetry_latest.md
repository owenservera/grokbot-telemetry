# sandbox_telemetry_parse — 2026-11-30 16:21:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1938138 lines=4290
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4282 |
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
| `chromeBrowserPssKb` | {'int': 4282} |
| `chromeGpuPssKb` | {'int': 4282} |
| `chromeOtherPssKb` | {'int': 4282} |
| `chromeProcesses` | {'int': 4282} |
| `chromeProfiles` | {'int': 4282} |
| `chromeRendererMaxPssKb` | {'int': 4282} |
| `chromeRendererPssKb` | {'int': 4282} |
| `chromeRenderers` | {'int': 4282} |
| `chromeTabs` | {'int': 4282} |
| `chromeTabsProbedProfiles` | {'int': 4282} |
| `chromeUtilityPssKb` | {'int': 4282} |
| `desktopPssKb` | {'int': 4282} |
| `hostPssKb` | {'int': 4282} |
| `kind` | {'str': 4282} |
| `memAvailableKb` | {'int': 4282} |
| `memTotalKb` | {'int': 4282} |
| `otherPssKb` | {'int': 4282} |
| `processes` | {'int': 4282} |
| `pssFallbackProcesses` | {'int': 4282} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
