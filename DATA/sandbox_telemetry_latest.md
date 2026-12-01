# sandbox_telemetry_parse — 2026-12-01 04:18:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2165184 lines=4792
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4784 |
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
| `chromeBrowserPssKb` | {'int': 4784} |
| `chromeGpuPssKb` | {'int': 4784} |
| `chromeOtherPssKb` | {'int': 4784} |
| `chromeProcesses` | {'int': 4784} |
| `chromeProfiles` | {'int': 4784} |
| `chromeRendererMaxPssKb` | {'int': 4784} |
| `chromeRendererPssKb` | {'int': 4784} |
| `chromeRenderers` | {'int': 4784} |
| `chromeTabs` | {'int': 4784} |
| `chromeTabsProbedProfiles` | {'int': 4784} |
| `chromeUtilityPssKb` | {'int': 4784} |
| `desktopPssKb` | {'int': 4784} |
| `hostPssKb` | {'int': 4784} |
| `kind` | {'str': 4784} |
| `memAvailableKb` | {'int': 4784} |
| `memTotalKb` | {'int': 4784} |
| `otherPssKb` | {'int': 4784} |
| `processes` | {'int': 4784} |
| `pssFallbackProcesses` | {'int': 4784} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
