# sandbox_telemetry_parse — 2026-11-30 13:31:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1875680 lines=4152
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4144 |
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
| `chromeBrowserPssKb` | {'int': 4144} |
| `chromeGpuPssKb` | {'int': 4144} |
| `chromeOtherPssKb` | {'int': 4144} |
| `chromeProcesses` | {'int': 4144} |
| `chromeProfiles` | {'int': 4144} |
| `chromeRendererMaxPssKb` | {'int': 4144} |
| `chromeRendererPssKb` | {'int': 4144} |
| `chromeRenderers` | {'int': 4144} |
| `chromeTabs` | {'int': 4144} |
| `chromeTabsProbedProfiles` | {'int': 4144} |
| `chromeUtilityPssKb` | {'int': 4144} |
| `desktopPssKb` | {'int': 4144} |
| `hostPssKb` | {'int': 4144} |
| `kind` | {'str': 4144} |
| `memAvailableKb` | {'int': 4144} |
| `memTotalKb` | {'int': 4144} |
| `otherPssKb` | {'int': 4144} |
| `processes` | {'int': 4144} |
| `pssFallbackProcesses` | {'int': 4144} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
