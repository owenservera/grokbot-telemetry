# sandbox_telemetry_parse — 2026-12-08 15:39:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2814934 lines=6232
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6220 |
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
| `chromeBrowserPssKb` | {'int': 6220} |
| `chromeGpuPssKb` | {'int': 6220} |
| `chromeOtherPssKb` | {'int': 6220} |
| `chromeProcesses` | {'int': 6220} |
| `chromeProfiles` | {'int': 6220} |
| `chromeRendererMaxPssKb` | {'int': 6220} |
| `chromeRendererPssKb` | {'int': 6220} |
| `chromeRenderers` | {'int': 6220} |
| `chromeTabs` | {'int': 6220} |
| `chromeTabsProbedProfiles` | {'int': 6220} |
| `chromeUtilityPssKb` | {'int': 6220} |
| `desktopPssKb` | {'int': 6220} |
| `hostPssKb` | {'int': 6220} |
| `kind` | {'str': 6220} |
| `memAvailableKb` | {'int': 6220} |
| `memTotalKb` | {'int': 6220} |
| `otherPssKb` | {'int': 6220} |
| `processes` | {'int': 6220} |
| `pssFallbackProcesses` | {'int': 6220} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
