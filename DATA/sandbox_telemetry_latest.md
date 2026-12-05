# sandbox_telemetry_parse — 2026-12-05 12:02:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1311111 lines=2909
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2897 |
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
| `chromeBrowserPssKb` | {'int': 2897} |
| `chromeGpuPssKb` | {'int': 2897} |
| `chromeOtherPssKb` | {'int': 2897} |
| `chromeProcesses` | {'int': 2897} |
| `chromeProfiles` | {'int': 2897} |
| `chromeRendererMaxPssKb` | {'int': 2897} |
| `chromeRendererPssKb` | {'int': 2897} |
| `chromeRenderers` | {'int': 2897} |
| `chromeTabs` | {'int': 2897} |
| `chromeTabsProbedProfiles` | {'int': 2897} |
| `chromeUtilityPssKb` | {'int': 2897} |
| `desktopPssKb` | {'int': 2897} |
| `hostPssKb` | {'int': 2897} |
| `kind` | {'str': 2897} |
| `memAvailableKb` | {'int': 2897} |
| `memTotalKb` | {'int': 2897} |
| `otherPssKb` | {'int': 2897} |
| `processes` | {'int': 2897} |
| `pssFallbackProcesses` | {'int': 2897} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
