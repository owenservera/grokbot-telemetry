# sandbox_telemetry_parse — 2026-12-01 15:32:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2373636 lines=5253
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5245 |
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
| `chromeBrowserPssKb` | {'int': 5245} |
| `chromeGpuPssKb` | {'int': 5245} |
| `chromeOtherPssKb` | {'int': 5245} |
| `chromeProcesses` | {'int': 5245} |
| `chromeProfiles` | {'int': 5245} |
| `chromeRendererMaxPssKb` | {'int': 5245} |
| `chromeRendererPssKb` | {'int': 5245} |
| `chromeRenderers` | {'int': 5245} |
| `chromeTabs` | {'int': 5245} |
| `chromeTabsProbedProfiles` | {'int': 5245} |
| `chromeUtilityPssKb` | {'int': 5245} |
| `desktopPssKb` | {'int': 5245} |
| `hostPssKb` | {'int': 5245} |
| `kind` | {'str': 5245} |
| `memAvailableKb` | {'int': 5245} |
| `memTotalKb` | {'int': 5245} |
| `otherPssKb` | {'int': 5245} |
| `processes` | {'int': 5245} |
| `pssFallbackProcesses` | {'int': 5245} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
