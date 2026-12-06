# sandbox_telemetry_parse — 2026-12-06 23:09:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1977396 lines=4382
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4370 |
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
| `chromeBrowserPssKb` | {'int': 4370} |
| `chromeGpuPssKb` | {'int': 4370} |
| `chromeOtherPssKb` | {'int': 4370} |
| `chromeProcesses` | {'int': 4370} |
| `chromeProfiles` | {'int': 4370} |
| `chromeRendererMaxPssKb` | {'int': 4370} |
| `chromeRendererPssKb` | {'int': 4370} |
| `chromeRenderers` | {'int': 4370} |
| `chromeTabs` | {'int': 4370} |
| `chromeTabsProbedProfiles` | {'int': 4370} |
| `chromeUtilityPssKb` | {'int': 4370} |
| `desktopPssKb` | {'int': 4370} |
| `hostPssKb` | {'int': 4370} |
| `kind` | {'str': 4370} |
| `memAvailableKb` | {'int': 4370} |
| `memTotalKb` | {'int': 4370} |
| `otherPssKb` | {'int': 4370} |
| `processes` | {'int': 4370} |
| `pssFallbackProcesses` | {'int': 4370} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
