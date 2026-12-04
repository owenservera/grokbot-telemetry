# sandbox_telemetry_parse — 2026-12-04 16:58:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=970632 lines=2156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2144 |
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
| `chromeBrowserPssKb` | {'int': 2144} |
| `chromeGpuPssKb` | {'int': 2144} |
| `chromeOtherPssKb` | {'int': 2144} |
| `chromeProcesses` | {'int': 2144} |
| `chromeProfiles` | {'int': 2144} |
| `chromeRendererMaxPssKb` | {'int': 2144} |
| `chromeRendererPssKb` | {'int': 2144} |
| `chromeRenderers` | {'int': 2144} |
| `chromeTabs` | {'int': 2144} |
| `chromeTabsProbedProfiles` | {'int': 2144} |
| `chromeUtilityPssKb` | {'int': 2144} |
| `desktopPssKb` | {'int': 2144} |
| `hostPssKb` | {'int': 2144} |
| `kind` | {'str': 2144} |
| `memAvailableKb` | {'int': 2144} |
| `memTotalKb` | {'int': 2144} |
| `otherPssKb` | {'int': 2144} |
| `processes` | {'int': 2144} |
| `pssFallbackProcesses` | {'int': 2144} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
