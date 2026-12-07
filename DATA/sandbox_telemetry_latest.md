# sandbox_telemetry_parse — 2026-12-07 05:42:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2106449 lines=4667
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4655 |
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
| `chromeBrowserPssKb` | {'int': 4655} |
| `chromeGpuPssKb` | {'int': 4655} |
| `chromeOtherPssKb` | {'int': 4655} |
| `chromeProcesses` | {'int': 4655} |
| `chromeProfiles` | {'int': 4655} |
| `chromeRendererMaxPssKb` | {'int': 4655} |
| `chromeRendererPssKb` | {'int': 4655} |
| `chromeRenderers` | {'int': 4655} |
| `chromeTabs` | {'int': 4655} |
| `chromeTabsProbedProfiles` | {'int': 4655} |
| `chromeUtilityPssKb` | {'int': 4655} |
| `desktopPssKb` | {'int': 4655} |
| `hostPssKb` | {'int': 4655} |
| `kind` | {'str': 4655} |
| `memAvailableKb` | {'int': 4655} |
| `memTotalKb` | {'int': 4655} |
| `otherPssKb` | {'int': 4655} |
| `processes` | {'int': 4655} |
| `pssFallbackProcesses` | {'int': 4655} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
