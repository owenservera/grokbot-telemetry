# sandbox_telemetry_parse — 2026-12-10 09:36:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3650918 lines=8083
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8067 |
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
| `chromeBrowserPssKb` | {'int': 8067} |
| `chromeGpuPssKb` | {'int': 8067} |
| `chromeOtherPssKb` | {'int': 8067} |
| `chromeProcesses` | {'int': 8067} |
| `chromeProfiles` | {'int': 8067} |
| `chromeRendererMaxPssKb` | {'int': 8067} |
| `chromeRendererPssKb` | {'int': 8067} |
| `chromeRenderers` | {'int': 8067} |
| `chromeTabs` | {'int': 8067} |
| `chromeTabsProbedProfiles` | {'int': 8067} |
| `chromeUtilityPssKb` | {'int': 8067} |
| `desktopPssKb` | {'int': 8067} |
| `hostPssKb` | {'int': 8067} |
| `kind` | {'str': 8067} |
| `memAvailableKb` | {'int': 8067} |
| `memTotalKb` | {'int': 8067} |
| `otherPssKb` | {'int': 8067} |
| `processes` | {'int': 8067} |
| `pssFallbackProcesses` | {'int': 8067} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
