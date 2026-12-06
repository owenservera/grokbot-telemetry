# sandbox_telemetry_parse — 2026-12-06 17:53:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1874713 lines=4155
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4143 |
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
| `chromeBrowserPssKb` | {'int': 4143} |
| `chromeGpuPssKb` | {'int': 4143} |
| `chromeOtherPssKb` | {'int': 4143} |
| `chromeProcesses` | {'int': 4143} |
| `chromeProfiles` | {'int': 4143} |
| `chromeRendererMaxPssKb` | {'int': 4143} |
| `chromeRendererPssKb` | {'int': 4143} |
| `chromeRenderers` | {'int': 4143} |
| `chromeTabs` | {'int': 4143} |
| `chromeTabsProbedProfiles` | {'int': 4143} |
| `chromeUtilityPssKb` | {'int': 4143} |
| `desktopPssKb` | {'int': 4143} |
| `hostPssKb` | {'int': 4143} |
| `kind` | {'str': 4143} |
| `memAvailableKb` | {'int': 4143} |
| `memTotalKb` | {'int': 4143} |
| `otherPssKb` | {'int': 4143} |
| `processes` | {'int': 4143} |
| `pssFallbackProcesses` | {'int': 4143} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
