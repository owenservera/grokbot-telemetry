# sandbox_telemetry_parse — 2026-12-10 02:03:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3486646 lines=7720
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7704 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7704} |
| `chromeGpuPssKb` | {'int': 7704} |
| `chromeOtherPssKb` | {'int': 7704} |
| `chromeProcesses` | {'int': 7704} |
| `chromeProfiles` | {'int': 7704} |
| `chromeRendererMaxPssKb` | {'int': 7704} |
| `chromeRendererPssKb` | {'int': 7704} |
| `chromeRenderers` | {'int': 7704} |
| `chromeTabs` | {'int': 7704} |
| `chromeTabsProbedProfiles` | {'int': 7704} |
| `chromeUtilityPssKb` | {'int': 7704} |
| `desktopPssKb` | {'int': 7704} |
| `hostPssKb` | {'int': 7704} |
| `kind` | {'str': 7704} |
| `memAvailableKb` | {'int': 7704} |
| `memTotalKb` | {'int': 7704} |
| `otherPssKb` | {'int': 7704} |
| `processes` | {'int': 7704} |
| `pssFallbackProcesses` | {'int': 7704} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
