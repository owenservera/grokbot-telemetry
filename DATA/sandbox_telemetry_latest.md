# sandbox_telemetry_parse — 2026-12-08 16:09:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2826705 lines=6258
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6246 |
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
| `chromeBrowserPssKb` | {'int': 6246} |
| `chromeGpuPssKb` | {'int': 6246} |
| `chromeOtherPssKb` | {'int': 6246} |
| `chromeProcesses` | {'int': 6246} |
| `chromeProfiles` | {'int': 6246} |
| `chromeRendererMaxPssKb` | {'int': 6246} |
| `chromeRendererPssKb` | {'int': 6246} |
| `chromeRenderers` | {'int': 6246} |
| `chromeTabs` | {'int': 6246} |
| `chromeTabsProbedProfiles` | {'int': 6246} |
| `chromeUtilityPssKb` | {'int': 6246} |
| `desktopPssKb` | {'int': 6246} |
| `hostPssKb` | {'int': 6246} |
| `kind` | {'str': 6246} |
| `memAvailableKb` | {'int': 6246} |
| `memTotalKb` | {'int': 6246} |
| `otherPssKb` | {'int': 6246} |
| `processes` | {'int': 6246} |
| `pssFallbackProcesses` | {'int': 6246} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
