# sandbox_telemetry_parse — 2026-12-01 16:22:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2388710 lines=5288
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5278 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5278} |
| `chromeGpuPssKb` | {'int': 5278} |
| `chromeOtherPssKb` | {'int': 5278} |
| `chromeProcesses` | {'int': 5278} |
| `chromeProfiles` | {'int': 5278} |
| `chromeRendererMaxPssKb` | {'int': 5278} |
| `chromeRendererPssKb` | {'int': 5278} |
| `chromeRenderers` | {'int': 5278} |
| `chromeTabs` | {'int': 5278} |
| `chromeTabsProbedProfiles` | {'int': 5278} |
| `chromeUtilityPssKb` | {'int': 5278} |
| `desktopPssKb` | {'int': 5278} |
| `hostPssKb` | {'int': 5278} |
| `kind` | {'str': 5278} |
| `memAvailableKb` | {'int': 5278} |
| `memTotalKb` | {'int': 5278} |
| `otherPssKb` | {'int': 5278} |
| `processes` | {'int': 5278} |
| `pssFallbackProcesses` | {'int': 5278} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
