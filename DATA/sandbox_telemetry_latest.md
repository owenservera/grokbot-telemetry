# sandbox_telemetry_parse — 2026-11-30 17:20:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1959851 lines=4338
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4330 |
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
| `chromeBrowserPssKb` | {'int': 4330} |
| `chromeGpuPssKb` | {'int': 4330} |
| `chromeOtherPssKb` | {'int': 4330} |
| `chromeProcesses` | {'int': 4330} |
| `chromeProfiles` | {'int': 4330} |
| `chromeRendererMaxPssKb` | {'int': 4330} |
| `chromeRendererPssKb` | {'int': 4330} |
| `chromeRenderers` | {'int': 4330} |
| `chromeTabs` | {'int': 4330} |
| `chromeTabsProbedProfiles` | {'int': 4330} |
| `chromeUtilityPssKb` | {'int': 4330} |
| `desktopPssKb` | {'int': 4330} |
| `hostPssKb` | {'int': 4330} |
| `kind` | {'str': 4330} |
| `memAvailableKb` | {'int': 4330} |
| `memTotalKb` | {'int': 4330} |
| `otherPssKb` | {'int': 4330} |
| `processes` | {'int': 4330} |
| `pssFallbackProcesses` | {'int': 4330} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
