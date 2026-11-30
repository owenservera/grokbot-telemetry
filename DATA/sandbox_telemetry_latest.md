# sandbox_telemetry_parse — 2026-11-30 18:48:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1987927 lines=4400
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4392 |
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
| `chromeBrowserPssKb` | {'int': 4392} |
| `chromeGpuPssKb` | {'int': 4392} |
| `chromeOtherPssKb` | {'int': 4392} |
| `chromeProcesses` | {'int': 4392} |
| `chromeProfiles` | {'int': 4392} |
| `chromeRendererMaxPssKb` | {'int': 4392} |
| `chromeRendererPssKb` | {'int': 4392} |
| `chromeRenderers` | {'int': 4392} |
| `chromeTabs` | {'int': 4392} |
| `chromeTabsProbedProfiles` | {'int': 4392} |
| `chromeUtilityPssKb` | {'int': 4392} |
| `desktopPssKb` | {'int': 4392} |
| `hostPssKb` | {'int': 4392} |
| `kind` | {'str': 4392} |
| `memAvailableKb` | {'int': 4392} |
| `memTotalKb` | {'int': 4392} |
| `otherPssKb` | {'int': 4392} |
| `processes` | {'int': 4392} |
| `pssFallbackProcesses` | {'int': 4392} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
