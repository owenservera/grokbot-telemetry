# sandbox_telemetry_parse — 2026-12-06 19:17:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1903229 lines=4218
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4206 |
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
| `chromeBrowserPssKb` | {'int': 4206} |
| `chromeGpuPssKb` | {'int': 4206} |
| `chromeOtherPssKb` | {'int': 4206} |
| `chromeProcesses` | {'int': 4206} |
| `chromeProfiles` | {'int': 4206} |
| `chromeRendererMaxPssKb` | {'int': 4206} |
| `chromeRendererPssKb` | {'int': 4206} |
| `chromeRenderers` | {'int': 4206} |
| `chromeTabs` | {'int': 4206} |
| `chromeTabsProbedProfiles` | {'int': 4206} |
| `chromeUtilityPssKb` | {'int': 4206} |
| `desktopPssKb` | {'int': 4206} |
| `hostPssKb` | {'int': 4206} |
| `kind` | {'str': 4206} |
| `memAvailableKb` | {'int': 4206} |
| `memTotalKb` | {'int': 4206} |
| `otherPssKb` | {'int': 4206} |
| `processes` | {'int': 4206} |
| `pssFallbackProcesses` | {'int': 4206} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
