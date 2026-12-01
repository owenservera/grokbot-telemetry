# sandbox_telemetry_parse — 2026-12-01 09:46:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2257415 lines=4996
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4988 |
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
| `chromeBrowserPssKb` | {'int': 4988} |
| `chromeGpuPssKb` | {'int': 4988} |
| `chromeOtherPssKb` | {'int': 4988} |
| `chromeProcesses` | {'int': 4988} |
| `chromeProfiles` | {'int': 4988} |
| `chromeRendererMaxPssKb` | {'int': 4988} |
| `chromeRendererPssKb` | {'int': 4988} |
| `chromeRenderers` | {'int': 4988} |
| `chromeTabs` | {'int': 4988} |
| `chromeTabsProbedProfiles` | {'int': 4988} |
| `chromeUtilityPssKb` | {'int': 4988} |
| `desktopPssKb` | {'int': 4988} |
| `hostPssKb` | {'int': 4988} |
| `kind` | {'str': 4988} |
| `memAvailableKb` | {'int': 4988} |
| `memTotalKb` | {'int': 4988} |
| `otherPssKb` | {'int': 4988} |
| `processes` | {'int': 4988} |
| `pssFallbackProcesses` | {'int': 4988} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
