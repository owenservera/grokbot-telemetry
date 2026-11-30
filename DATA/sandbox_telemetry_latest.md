# sandbox_telemetry_parse — 2026-11-30 03:34:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1685230 lines=3731
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3723 |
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
| `chromeBrowserPssKb` | {'int': 3723} |
| `chromeGpuPssKb` | {'int': 3723} |
| `chromeOtherPssKb` | {'int': 3723} |
| `chromeProcesses` | {'int': 3723} |
| `chromeProfiles` | {'int': 3723} |
| `chromeRendererMaxPssKb` | {'int': 3723} |
| `chromeRendererPssKb` | {'int': 3723} |
| `chromeRenderers` | {'int': 3723} |
| `chromeTabs` | {'int': 3723} |
| `chromeTabsProbedProfiles` | {'int': 3723} |
| `chromeUtilityPssKb` | {'int': 3723} |
| `desktopPssKb` | {'int': 3723} |
| `hostPssKb` | {'int': 3723} |
| `kind` | {'str': 3723} |
| `memAvailableKb` | {'int': 3723} |
| `memTotalKb` | {'int': 3723} |
| `otherPssKb` | {'int': 3723} |
| `processes` | {'int': 3723} |
| `pssFallbackProcesses` | {'int': 3723} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
