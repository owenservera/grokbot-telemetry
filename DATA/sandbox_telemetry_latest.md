# sandbox_telemetry_parse — 2026-12-05 04:54:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1193108 lines=2648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2636 |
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
| `chromeBrowserPssKb` | {'int': 2636} |
| `chromeGpuPssKb` | {'int': 2636} |
| `chromeOtherPssKb` | {'int': 2636} |
| `chromeProcesses` | {'int': 2636} |
| `chromeProfiles` | {'int': 2636} |
| `chromeRendererMaxPssKb` | {'int': 2636} |
| `chromeRendererPssKb` | {'int': 2636} |
| `chromeRenderers` | {'int': 2636} |
| `chromeTabs` | {'int': 2636} |
| `chromeTabsProbedProfiles` | {'int': 2636} |
| `chromeUtilityPssKb` | {'int': 2636} |
| `desktopPssKb` | {'int': 2636} |
| `hostPssKb` | {'int': 2636} |
| `kind` | {'str': 2636} |
| `memAvailableKb` | {'int': 2636} |
| `memTotalKb` | {'int': 2636} |
| `otherPssKb` | {'int': 2636} |
| `processes` | {'int': 2636} |
| `pssFallbackProcesses` | {'int': 2636} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
