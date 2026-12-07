# sandbox_telemetry_parse — 2026-12-07 09:18:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2182077 lines=4834
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4822 |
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
| `chromeBrowserPssKb` | {'int': 4822} |
| `chromeGpuPssKb` | {'int': 4822} |
| `chromeOtherPssKb` | {'int': 4822} |
| `chromeProcesses` | {'int': 4822} |
| `chromeProfiles` | {'int': 4822} |
| `chromeRendererMaxPssKb` | {'int': 4822} |
| `chromeRendererPssKb` | {'int': 4822} |
| `chromeRenderers` | {'int': 4822} |
| `chromeTabs` | {'int': 4822} |
| `chromeTabsProbedProfiles` | {'int': 4822} |
| `chromeUtilityPssKb` | {'int': 4822} |
| `desktopPssKb` | {'int': 4822} |
| `hostPssKb` | {'int': 4822} |
| `kind` | {'str': 4822} |
| `memAvailableKb` | {'int': 4822} |
| `memTotalKb` | {'int': 4822} |
| `otherPssKb` | {'int': 4822} |
| `processes` | {'int': 4822} |
| `pssFallbackProcesses` | {'int': 4822} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
