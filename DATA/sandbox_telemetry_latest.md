# sandbox_telemetry_parse — 2026-12-01 01:12:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2104124 lines=4657
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4649 |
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
| `chromeBrowserPssKb` | {'int': 4649} |
| `chromeGpuPssKb` | {'int': 4649} |
| `chromeOtherPssKb` | {'int': 4649} |
| `chromeProcesses` | {'int': 4649} |
| `chromeProfiles` | {'int': 4649} |
| `chromeRendererMaxPssKb` | {'int': 4649} |
| `chromeRendererPssKb` | {'int': 4649} |
| `chromeRenderers` | {'int': 4649} |
| `chromeTabs` | {'int': 4649} |
| `chromeTabsProbedProfiles` | {'int': 4649} |
| `chromeUtilityPssKb` | {'int': 4649} |
| `desktopPssKb` | {'int': 4649} |
| `hostPssKb` | {'int': 4649} |
| `kind` | {'str': 4649} |
| `memAvailableKb` | {'int': 4649} |
| `memTotalKb` | {'int': 4649} |
| `otherPssKb` | {'int': 4649} |
| `processes` | {'int': 4649} |
| `pssFallbackProcesses` | {'int': 4649} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
