# sandbox_telemetry_parse — 2026-12-09 02:54:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3034057 lines=6718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6704 |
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
| `chromeBrowserPssKb` | {'int': 6704} |
| `chromeGpuPssKb` | {'int': 6704} |
| `chromeOtherPssKb` | {'int': 6704} |
| `chromeProcesses` | {'int': 6704} |
| `chromeProfiles` | {'int': 6704} |
| `chromeRendererMaxPssKb` | {'int': 6704} |
| `chromeRendererPssKb` | {'int': 6704} |
| `chromeRenderers` | {'int': 6704} |
| `chromeTabs` | {'int': 6704} |
| `chromeTabsProbedProfiles` | {'int': 6704} |
| `chromeUtilityPssKb` | {'int': 6704} |
| `desktopPssKb` | {'int': 6704} |
| `hostPssKb` | {'int': 6704} |
| `kind` | {'str': 6704} |
| `memAvailableKb` | {'int': 6704} |
| `memTotalKb` | {'int': 6704} |
| `otherPssKb` | {'int': 6704} |
| `processes` | {'int': 6704} |
| `pssFallbackProcesses` | {'int': 6704} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
