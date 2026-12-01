# sandbox_telemetry_parse — 2026-12-01 01:00:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2100056 lines=4648
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4640 |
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
| `chromeBrowserPssKb` | {'int': 4640} |
| `chromeGpuPssKb` | {'int': 4640} |
| `chromeOtherPssKb` | {'int': 4640} |
| `chromeProcesses` | {'int': 4640} |
| `chromeProfiles` | {'int': 4640} |
| `chromeRendererMaxPssKb` | {'int': 4640} |
| `chromeRendererPssKb` | {'int': 4640} |
| `chromeRenderers` | {'int': 4640} |
| `chromeTabs` | {'int': 4640} |
| `chromeTabsProbedProfiles` | {'int': 4640} |
| `chromeUtilityPssKb` | {'int': 4640} |
| `desktopPssKb` | {'int': 4640} |
| `hostPssKb` | {'int': 4640} |
| `kind` | {'str': 4640} |
| `memAvailableKb` | {'int': 4640} |
| `memTotalKb` | {'int': 4640} |
| `otherPssKb` | {'int': 4640} |
| `processes` | {'int': 4640} |
| `pssFallbackProcesses` | {'int': 4640} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
