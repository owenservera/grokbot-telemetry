# sandbox_telemetry_parse — 2026-12-10 19:28:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3848983 lines=8522
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8504 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8504} |
| `chromeGpuPssKb` | {'int': 8504} |
| `chromeOtherPssKb` | {'int': 8504} |
| `chromeProcesses` | {'int': 8504} |
| `chromeProfiles` | {'int': 8504} |
| `chromeRendererMaxPssKb` | {'int': 8504} |
| `chromeRendererPssKb` | {'int': 8504} |
| `chromeRenderers` | {'int': 8504} |
| `chromeTabs` | {'int': 8504} |
| `chromeTabsProbedProfiles` | {'int': 8504} |
| `chromeUtilityPssKb` | {'int': 8504} |
| `desktopPssKb` | {'int': 8504} |
| `hostPssKb` | {'int': 8504} |
| `kind` | {'str': 8504} |
| `memAvailableKb` | {'int': 8504} |
| `memTotalKb` | {'int': 8504} |
| `otherPssKb` | {'int': 8504} |
| `processes` | {'int': 8504} |
| `pssFallbackProcesses` | {'int': 8504} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
