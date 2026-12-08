# sandbox_telemetry_parse — 2026-12-08 01:58:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2528066 lines=5598
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5586 |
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
| `chromeBrowserPssKb` | {'int': 5586} |
| `chromeGpuPssKb` | {'int': 5586} |
| `chromeOtherPssKb` | {'int': 5586} |
| `chromeProcesses` | {'int': 5586} |
| `chromeProfiles` | {'int': 5586} |
| `chromeRendererMaxPssKb` | {'int': 5586} |
| `chromeRendererPssKb` | {'int': 5586} |
| `chromeRenderers` | {'int': 5586} |
| `chromeTabs` | {'int': 5586} |
| `chromeTabsProbedProfiles` | {'int': 5586} |
| `chromeUtilityPssKb` | {'int': 5586} |
| `desktopPssKb` | {'int': 5586} |
| `hostPssKb` | {'int': 5586} |
| `kind` | {'str': 5586} |
| `memAvailableKb` | {'int': 5586} |
| `memTotalKb` | {'int': 5586} |
| `otherPssKb` | {'int': 5586} |
| `processes` | {'int': 5586} |
| `pssFallbackProcesses` | {'int': 5586} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
