# sandbox_telemetry_parse — 2026-11-30 10:53:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1822275 lines=4034
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4026 |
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
| `chromeBrowserPssKb` | {'int': 4026} |
| `chromeGpuPssKb` | {'int': 4026} |
| `chromeOtherPssKb` | {'int': 4026} |
| `chromeProcesses` | {'int': 4026} |
| `chromeProfiles` | {'int': 4026} |
| `chromeRendererMaxPssKb` | {'int': 4026} |
| `chromeRendererPssKb` | {'int': 4026} |
| `chromeRenderers` | {'int': 4026} |
| `chromeTabs` | {'int': 4026} |
| `chromeTabsProbedProfiles` | {'int': 4026} |
| `chromeUtilityPssKb` | {'int': 4026} |
| `desktopPssKb` | {'int': 4026} |
| `hostPssKb` | {'int': 4026} |
| `kind` | {'str': 4026} |
| `memAvailableKb` | {'int': 4026} |
| `memTotalKb` | {'int': 4026} |
| `otherPssKb` | {'int': 4026} |
| `processes` | {'int': 4026} |
| `pssFallbackProcesses` | {'int': 4026} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
