# sandbox_telemetry_parse — 2026-12-05 10:36:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1286689 lines=2855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2843 |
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
| `chromeBrowserPssKb` | {'int': 2843} |
| `chromeGpuPssKb` | {'int': 2843} |
| `chromeOtherPssKb` | {'int': 2843} |
| `chromeProcesses` | {'int': 2843} |
| `chromeProfiles` | {'int': 2843} |
| `chromeRendererMaxPssKb` | {'int': 2843} |
| `chromeRendererPssKb` | {'int': 2843} |
| `chromeRenderers` | {'int': 2843} |
| `chromeTabs` | {'int': 2843} |
| `chromeTabsProbedProfiles` | {'int': 2843} |
| `chromeUtilityPssKb` | {'int': 2843} |
| `desktopPssKb` | {'int': 2843} |
| `hostPssKb` | {'int': 2843} |
| `kind` | {'str': 2843} |
| `memAvailableKb` | {'int': 2843} |
| `memTotalKb` | {'int': 2843} |
| `otherPssKb` | {'int': 2843} |
| `processes` | {'int': 2843} |
| `pssFallbackProcesses` | {'int': 2843} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
