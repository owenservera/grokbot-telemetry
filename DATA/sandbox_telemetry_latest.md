# sandbox_telemetry_parse — 2026-12-01 05:26:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2183722 lines=4833
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4825 |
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
| `chromeBrowserPssKb` | {'int': 4825} |
| `chromeGpuPssKb` | {'int': 4825} |
| `chromeOtherPssKb` | {'int': 4825} |
| `chromeProcesses` | {'int': 4825} |
| `chromeProfiles` | {'int': 4825} |
| `chromeRendererMaxPssKb` | {'int': 4825} |
| `chromeRendererPssKb` | {'int': 4825} |
| `chromeRenderers` | {'int': 4825} |
| `chromeTabs` | {'int': 4825} |
| `chromeTabsProbedProfiles` | {'int': 4825} |
| `chromeUtilityPssKb` | {'int': 4825} |
| `desktopPssKb` | {'int': 4825} |
| `hostPssKb` | {'int': 4825} |
| `kind` | {'str': 4825} |
| `memAvailableKb` | {'int': 4825} |
| `memTotalKb` | {'int': 4825} |
| `otherPssKb` | {'int': 4825} |
| `processes` | {'int': 4825} |
| `pssFallbackProcesses` | {'int': 4825} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
