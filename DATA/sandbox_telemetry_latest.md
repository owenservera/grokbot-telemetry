# sandbox_telemetry_parse — 2026-12-07 00:24:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2005931 lines=4445
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4433 |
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
| `chromeBrowserPssKb` | {'int': 4433} |
| `chromeGpuPssKb` | {'int': 4433} |
| `chromeOtherPssKb` | {'int': 4433} |
| `chromeProcesses` | {'int': 4433} |
| `chromeProfiles` | {'int': 4433} |
| `chromeRendererMaxPssKb` | {'int': 4433} |
| `chromeRendererPssKb` | {'int': 4433} |
| `chromeRenderers` | {'int': 4433} |
| `chromeTabs` | {'int': 4433} |
| `chromeTabsProbedProfiles` | {'int': 4433} |
| `chromeUtilityPssKb` | {'int': 4433} |
| `desktopPssKb` | {'int': 4433} |
| `hostPssKb` | {'int': 4433} |
| `kind` | {'str': 4433} |
| `memAvailableKb` | {'int': 4433} |
| `memTotalKb` | {'int': 4433} |
| `otherPssKb` | {'int': 4433} |
| `processes` | {'int': 4433} |
| `pssFallbackProcesses` | {'int': 4433} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
