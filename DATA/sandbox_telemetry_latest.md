# sandbox_telemetry_parse — 2026-12-01 20:04:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2451136 lines=5426
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5416 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5416} |
| `chromeGpuPssKb` | {'int': 5416} |
| `chromeOtherPssKb` | {'int': 5416} |
| `chromeProcesses` | {'int': 5416} |
| `chromeProfiles` | {'int': 5416} |
| `chromeRendererMaxPssKb` | {'int': 5416} |
| `chromeRendererPssKb` | {'int': 5416} |
| `chromeRenderers` | {'int': 5416} |
| `chromeTabs` | {'int': 5416} |
| `chromeTabsProbedProfiles` | {'int': 5416} |
| `chromeUtilityPssKb` | {'int': 5416} |
| `desktopPssKb` | {'int': 5416} |
| `hostPssKb` | {'int': 5416} |
| `kind` | {'str': 5416} |
| `memAvailableKb` | {'int': 5416} |
| `memTotalKb` | {'int': 5416} |
| `otherPssKb` | {'int': 5416} |
| `processes` | {'int': 5416} |
| `pssFallbackProcesses` | {'int': 5416} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
