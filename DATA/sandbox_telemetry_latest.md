# sandbox_telemetry_parse — 2026-12-06 22:07:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1961124 lines=4346
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4334 |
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
| `chromeBrowserPssKb` | {'int': 4334} |
| `chromeGpuPssKb` | {'int': 4334} |
| `chromeOtherPssKb` | {'int': 4334} |
| `chromeProcesses` | {'int': 4334} |
| `chromeProfiles` | {'int': 4334} |
| `chromeRendererMaxPssKb` | {'int': 4334} |
| `chromeRendererPssKb` | {'int': 4334} |
| `chromeRenderers` | {'int': 4334} |
| `chromeTabs` | {'int': 4334} |
| `chromeTabsProbedProfiles` | {'int': 4334} |
| `chromeUtilityPssKb` | {'int': 4334} |
| `desktopPssKb` | {'int': 4334} |
| `hostPssKb` | {'int': 4334} |
| `kind` | {'str': 4334} |
| `memAvailableKb` | {'int': 4334} |
| `memTotalKb` | {'int': 4334} |
| `otherPssKb` | {'int': 4334} |
| `processes` | {'int': 4334} |
| `pssFallbackProcesses` | {'int': 4334} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
