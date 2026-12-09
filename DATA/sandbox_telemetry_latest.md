# sandbox_telemetry_parse — 2026-12-09 16:11:46 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3295933 lines=7297
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7283 |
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
| `chromeBrowserPssKb` | {'int': 7283} |
| `chromeGpuPssKb` | {'int': 7283} |
| `chromeOtherPssKb` | {'int': 7283} |
| `chromeProcesses` | {'int': 7283} |
| `chromeProfiles` | {'int': 7283} |
| `chromeRendererMaxPssKb` | {'int': 7283} |
| `chromeRendererPssKb` | {'int': 7283} |
| `chromeRenderers` | {'int': 7283} |
| `chromeTabs` | {'int': 7283} |
| `chromeTabsProbedProfiles` | {'int': 7283} |
| `chromeUtilityPssKb` | {'int': 7283} |
| `desktopPssKb` | {'int': 7283} |
| `hostPssKb` | {'int': 7283} |
| `kind` | {'str': 7283} |
| `memAvailableKb` | {'int': 7283} |
| `memTotalKb` | {'int': 7283} |
| `otherPssKb` | {'int': 7283} |
| `processes` | {'int': 7283} |
| `pssFallbackProcesses` | {'int': 7283} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
