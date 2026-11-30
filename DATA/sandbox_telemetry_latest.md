# sandbox_telemetry_parse — 2026-11-30 08:43:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1782476 lines=3946
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3938 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 3938} |
| `chromeGpuPssKb` | {'int': 3938} |
| `chromeOtherPssKb` | {'int': 3938} |
| `chromeProcesses` | {'int': 3938} |
| `chromeProfiles` | {'int': 3938} |
| `chromeRendererMaxPssKb` | {'int': 3938} |
| `chromeRendererPssKb` | {'int': 3938} |
| `chromeRenderers` | {'int': 3938} |
| `chromeTabs` | {'int': 3938} |
| `chromeTabsProbedProfiles` | {'int': 3938} |
| `chromeUtilityPssKb` | {'int': 3938} |
| `desktopPssKb` | {'int': 3938} |
| `hostPssKb` | {'int': 3938} |
| `kind` | {'str': 3938} |
| `memAvailableKb` | {'int': 3938} |
| `memTotalKb` | {'int': 3938} |
| `otherPssKb` | {'int': 3938} |
| `processes` | {'int': 3938} |
| `pssFallbackProcesses` | {'int': 3938} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
