# sandbox_telemetry_parse — 2026-11-29 08:52:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1310980 lines=2904
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2896 |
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
| `chromeBrowserPssKb` | {'int': 2896} |
| `chromeGpuPssKb` | {'int': 2896} |
| `chromeOtherPssKb` | {'int': 2896} |
| `chromeProcesses` | {'int': 2896} |
| `chromeProfiles` | {'int': 2896} |
| `chromeRendererMaxPssKb` | {'int': 2896} |
| `chromeRendererPssKb` | {'int': 2896} |
| `chromeRenderers` | {'int': 2896} |
| `chromeTabs` | {'int': 2896} |
| `chromeTabsProbedProfiles` | {'int': 2896} |
| `chromeUtilityPssKb` | {'int': 2896} |
| `desktopPssKb` | {'int': 2896} |
| `hostPssKb` | {'int': 2896} |
| `kind` | {'str': 2896} |
| `memAvailableKb` | {'int': 2896} |
| `memTotalKb` | {'int': 2896} |
| `otherPssKb` | {'int': 2896} |
| `processes` | {'int': 2896} |
| `pssFallbackProcesses` | {'int': 2896} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
