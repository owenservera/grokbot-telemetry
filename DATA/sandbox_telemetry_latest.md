# sandbox_telemetry_parse — 2026-12-06 15:56:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1831242 lines=4059
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4047 |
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
| `chromeBrowserPssKb` | {'int': 4047} |
| `chromeGpuPssKb` | {'int': 4047} |
| `chromeOtherPssKb` | {'int': 4047} |
| `chromeProcesses` | {'int': 4047} |
| `chromeProfiles` | {'int': 4047} |
| `chromeRendererMaxPssKb` | {'int': 4047} |
| `chromeRendererPssKb` | {'int': 4047} |
| `chromeRenderers` | {'int': 4047} |
| `chromeTabs` | {'int': 4047} |
| `chromeTabsProbedProfiles` | {'int': 4047} |
| `chromeUtilityPssKb` | {'int': 4047} |
| `desktopPssKb` | {'int': 4047} |
| `hostPssKb` | {'int': 4047} |
| `kind` | {'str': 4047} |
| `memAvailableKb` | {'int': 4047} |
| `memTotalKb` | {'int': 4047} |
| `otherPssKb` | {'int': 4047} |
| `processes` | {'int': 4047} |
| `pssFallbackProcesses` | {'int': 4047} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
