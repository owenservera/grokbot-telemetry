# sandbox_telemetry_parse — 2026-12-01 06:57:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2206775 lines=4884
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4876 |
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
| `chromeBrowserPssKb` | {'int': 4876} |
| `chromeGpuPssKb` | {'int': 4876} |
| `chromeOtherPssKb` | {'int': 4876} |
| `chromeProcesses` | {'int': 4876} |
| `chromeProfiles` | {'int': 4876} |
| `chromeRendererMaxPssKb` | {'int': 4876} |
| `chromeRendererPssKb` | {'int': 4876} |
| `chromeRenderers` | {'int': 4876} |
| `chromeTabs` | {'int': 4876} |
| `chromeTabsProbedProfiles` | {'int': 4876} |
| `chromeUtilityPssKb` | {'int': 4876} |
| `desktopPssKb` | {'int': 4876} |
| `hostPssKb` | {'int': 4876} |
| `kind` | {'str': 4876} |
| `memAvailableKb` | {'int': 4876} |
| `memTotalKb` | {'int': 4876} |
| `otherPssKb` | {'int': 4876} |
| `processes` | {'int': 4876} |
| `pssFallbackProcesses` | {'int': 4876} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
