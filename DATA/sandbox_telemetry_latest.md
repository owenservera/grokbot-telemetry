# sandbox_telemetry_parse — 2026-12-11 01:13:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3964931 lines=8778
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8760 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8760} |
| `chromeGpuPssKb` | {'int': 8760} |
| `chromeOtherPssKb` | {'int': 8760} |
| `chromeProcesses` | {'int': 8760} |
| `chromeProfiles` | {'int': 8760} |
| `chromeRendererMaxPssKb` | {'int': 8760} |
| `chromeRendererPssKb` | {'int': 8760} |
| `chromeRenderers` | {'int': 8760} |
| `chromeTabs` | {'int': 8760} |
| `chromeTabsProbedProfiles` | {'int': 8760} |
| `chromeUtilityPssKb` | {'int': 8760} |
| `desktopPssKb` | {'int': 8760} |
| `hostPssKb` | {'int': 8760} |
| `kind` | {'str': 8760} |
| `memAvailableKb` | {'int': 8760} |
| `memTotalKb` | {'int': 8760} |
| `otherPssKb` | {'int': 8760} |
| `processes` | {'int': 8760} |
| `pssFallbackProcesses` | {'int': 8760} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
