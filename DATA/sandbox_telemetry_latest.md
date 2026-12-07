# sandbox_telemetry_parse — 2026-12-07 11:06:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2222394 lines=4923
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4911 |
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
| `chromeBrowserPssKb` | {'int': 4911} |
| `chromeGpuPssKb` | {'int': 4911} |
| `chromeOtherPssKb` | {'int': 4911} |
| `chromeProcesses` | {'int': 4911} |
| `chromeProfiles` | {'int': 4911} |
| `chromeRendererMaxPssKb` | {'int': 4911} |
| `chromeRendererPssKb` | {'int': 4911} |
| `chromeRenderers` | {'int': 4911} |
| `chromeTabs` | {'int': 4911} |
| `chromeTabsProbedProfiles` | {'int': 4911} |
| `chromeUtilityPssKb` | {'int': 4911} |
| `desktopPssKb` | {'int': 4911} |
| `hostPssKb` | {'int': 4911} |
| `kind` | {'str': 4911} |
| `memAvailableKb` | {'int': 4911} |
| `memTotalKb` | {'int': 4911} |
| `otherPssKb` | {'int': 4911} |
| `processes` | {'int': 4911} |
| `pssFallbackProcesses` | {'int': 4911} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
