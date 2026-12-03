# sandbox_telemetry_parse — 2026-12-03 05:53:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=297067 lines=665
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 655 |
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
| `chromeBrowserPssKb` | {'int': 655} |
| `chromeGpuPssKb` | {'int': 655} |
| `chromeOtherPssKb` | {'int': 655} |
| `chromeProcesses` | {'int': 655} |
| `chromeProfiles` | {'int': 655} |
| `chromeRendererMaxPssKb` | {'int': 655} |
| `chromeRendererPssKb` | {'int': 655} |
| `chromeRenderers` | {'int': 655} |
| `chromeTabs` | {'int': 655} |
| `chromeTabsProbedProfiles` | {'int': 655} |
| `chromeUtilityPssKb` | {'int': 655} |
| `desktopPssKb` | {'int': 655} |
| `hostPssKb` | {'int': 655} |
| `kind` | {'str': 655} |
| `memAvailableKb` | {'int': 655} |
| `memTotalKb` | {'int': 655} |
| `otherPssKb` | {'int': 655} |
| `processes` | {'int': 655} |
| `pssFallbackProcesses` | {'int': 655} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
