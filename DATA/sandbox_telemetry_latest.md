# sandbox_telemetry_parse — 2026-12-01 23:24:45 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2514001 lines=5565
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5555 |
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
| `chromeBrowserPssKb` | {'int': 5555} |
| `chromeGpuPssKb` | {'int': 5555} |
| `chromeOtherPssKb` | {'int': 5555} |
| `chromeProcesses` | {'int': 5555} |
| `chromeProfiles` | {'int': 5555} |
| `chromeRendererMaxPssKb` | {'int': 5555} |
| `chromeRendererPssKb` | {'int': 5555} |
| `chromeRenderers` | {'int': 5555} |
| `chromeTabs` | {'int': 5555} |
| `chromeTabsProbedProfiles` | {'int': 5555} |
| `chromeUtilityPssKb` | {'int': 5555} |
| `desktopPssKb` | {'int': 5555} |
| `hostPssKb` | {'int': 5555} |
| `kind` | {'str': 5555} |
| `memAvailableKb` | {'int': 5555} |
| `memTotalKb` | {'int': 5555} |
| `otherPssKb` | {'int': 5555} |
| `processes` | {'int': 5555} |
| `pssFallbackProcesses` | {'int': 5555} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
