# sandbox_telemetry_parse — 2026-12-09 07:11:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3115451 lines=6898
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6884 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6884} |
| `chromeGpuPssKb` | {'int': 6884} |
| `chromeOtherPssKb` | {'int': 6884} |
| `chromeProcesses` | {'int': 6884} |
| `chromeProfiles` | {'int': 6884} |
| `chromeRendererMaxPssKb` | {'int': 6884} |
| `chromeRendererPssKb` | {'int': 6884} |
| `chromeRenderers` | {'int': 6884} |
| `chromeTabs` | {'int': 6884} |
| `chromeTabsProbedProfiles` | {'int': 6884} |
| `chromeUtilityPssKb` | {'int': 6884} |
| `desktopPssKb` | {'int': 6884} |
| `hostPssKb` | {'int': 6884} |
| `kind` | {'str': 6884} |
| `memAvailableKb` | {'int': 6884} |
| `memTotalKb` | {'int': 6884} |
| `otherPssKb` | {'int': 6884} |
| `processes` | {'int': 6884} |
| `pssFallbackProcesses` | {'int': 6884} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
