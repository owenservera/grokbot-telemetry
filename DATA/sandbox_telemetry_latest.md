# sandbox_telemetry_parse — 2026-11-29 00:58:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1139498 lines=2525
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2517 |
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
| `chromeBrowserPssKb` | {'int': 2517} |
| `chromeGpuPssKb` | {'int': 2517} |
| `chromeOtherPssKb` | {'int': 2517} |
| `chromeProcesses` | {'int': 2517} |
| `chromeProfiles` | {'int': 2517} |
| `chromeRendererMaxPssKb` | {'int': 2517} |
| `chromeRendererPssKb` | {'int': 2517} |
| `chromeRenderers` | {'int': 2517} |
| `chromeTabs` | {'int': 2517} |
| `chromeTabsProbedProfiles` | {'int': 2517} |
| `chromeUtilityPssKb` | {'int': 2517} |
| `desktopPssKb` | {'int': 2517} |
| `hostPssKb` | {'int': 2517} |
| `kind` | {'str': 2517} |
| `memAvailableKb` | {'int': 2517} |
| `memTotalKb` | {'int': 2517} |
| `otherPssKb` | {'int': 2517} |
| `processes` | {'int': 2517} |
| `pssFallbackProcesses` | {'int': 2517} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
