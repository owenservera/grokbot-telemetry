# sandbox_telemetry_parse — 2026-12-09 14:43:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3265589 lines=7230
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7216 |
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
| `chromeBrowserPssKb` | {'int': 7216} |
| `chromeGpuPssKb` | {'int': 7216} |
| `chromeOtherPssKb` | {'int': 7216} |
| `chromeProcesses` | {'int': 7216} |
| `chromeProfiles` | {'int': 7216} |
| `chromeRendererMaxPssKb` | {'int': 7216} |
| `chromeRendererPssKb` | {'int': 7216} |
| `chromeRenderers` | {'int': 7216} |
| `chromeTabs` | {'int': 7216} |
| `chromeTabsProbedProfiles` | {'int': 7216} |
| `chromeUtilityPssKb` | {'int': 7216} |
| `desktopPssKb` | {'int': 7216} |
| `hostPssKb` | {'int': 7216} |
| `kind` | {'str': 7216} |
| `memAvailableKb` | {'int': 7216} |
| `memTotalKb` | {'int': 7216} |
| `otherPssKb` | {'int': 7216} |
| `processes` | {'int': 7216} |
| `pssFallbackProcesses` | {'int': 7216} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
