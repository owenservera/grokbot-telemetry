# sandbox_telemetry_parse — 2026-12-09 21:22:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3396192 lines=7520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7504 |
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
| `chromeBrowserPssKb` | {'int': 7504} |
| `chromeGpuPssKb` | {'int': 7504} |
| `chromeOtherPssKb` | {'int': 7504} |
| `chromeProcesses` | {'int': 7504} |
| `chromeProfiles` | {'int': 7504} |
| `chromeRendererMaxPssKb` | {'int': 7504} |
| `chromeRendererPssKb` | {'int': 7504} |
| `chromeRenderers` | {'int': 7504} |
| `chromeTabs` | {'int': 7504} |
| `chromeTabsProbedProfiles` | {'int': 7504} |
| `chromeUtilityPssKb` | {'int': 7504} |
| `desktopPssKb` | {'int': 7504} |
| `hostPssKb` | {'int': 7504} |
| `kind` | {'str': 7504} |
| `memAvailableKb` | {'int': 7504} |
| `memTotalKb` | {'int': 7504} |
| `otherPssKb` | {'int': 7504} |
| `processes` | {'int': 7504} |
| `pssFallbackProcesses` | {'int': 7504} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
