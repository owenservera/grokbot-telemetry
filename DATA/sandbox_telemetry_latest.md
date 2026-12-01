# sandbox_telemetry_parse — 2026-12-01 08:11:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2229836 lines=4935
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4927 |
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
| `chromeBrowserPssKb` | {'int': 4927} |
| `chromeGpuPssKb` | {'int': 4927} |
| `chromeOtherPssKb` | {'int': 4927} |
| `chromeProcesses` | {'int': 4927} |
| `chromeProfiles` | {'int': 4927} |
| `chromeRendererMaxPssKb` | {'int': 4927} |
| `chromeRendererPssKb` | {'int': 4927} |
| `chromeRenderers` | {'int': 4927} |
| `chromeTabs` | {'int': 4927} |
| `chromeTabsProbedProfiles` | {'int': 4927} |
| `chromeUtilityPssKb` | {'int': 4927} |
| `desktopPssKb` | {'int': 4927} |
| `hostPssKb` | {'int': 4927} |
| `kind` | {'str': 4927} |
| `memAvailableKb` | {'int': 4927} |
| `memTotalKb` | {'int': 4927} |
| `otherPssKb` | {'int': 4927} |
| `processes` | {'int': 4927} |
| `pssFallbackProcesses` | {'int': 4927} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
