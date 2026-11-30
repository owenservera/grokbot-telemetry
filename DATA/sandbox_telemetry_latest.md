# sandbox_telemetry_parse — 2026-11-30 06:04:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1733156 lines=3837
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3829 |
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
| `chromeBrowserPssKb` | {'int': 3829} |
| `chromeGpuPssKb` | {'int': 3829} |
| `chromeOtherPssKb` | {'int': 3829} |
| `chromeProcesses` | {'int': 3829} |
| `chromeProfiles` | {'int': 3829} |
| `chromeRendererMaxPssKb` | {'int': 3829} |
| `chromeRendererPssKb` | {'int': 3829} |
| `chromeRenderers` | {'int': 3829} |
| `chromeTabs` | {'int': 3829} |
| `chromeTabsProbedProfiles` | {'int': 3829} |
| `chromeUtilityPssKb` | {'int': 3829} |
| `desktopPssKb` | {'int': 3829} |
| `hostPssKb` | {'int': 3829} |
| `kind` | {'str': 3829} |
| `memAvailableKb` | {'int': 3829} |
| `memTotalKb` | {'int': 3829} |
| `otherPssKb` | {'int': 3829} |
| `processes` | {'int': 3829} |
| `pssFallbackProcesses` | {'int': 3829} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
