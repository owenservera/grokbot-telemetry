# sandbox_telemetry_parse — 2026-12-05 06:52:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1224756 lines=2718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2706 |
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
| `chromeBrowserPssKb` | {'int': 2706} |
| `chromeGpuPssKb` | {'int': 2706} |
| `chromeOtherPssKb` | {'int': 2706} |
| `chromeProcesses` | {'int': 2706} |
| `chromeProfiles` | {'int': 2706} |
| `chromeRendererMaxPssKb` | {'int': 2706} |
| `chromeRendererPssKb` | {'int': 2706} |
| `chromeRenderers` | {'int': 2706} |
| `chromeTabs` | {'int': 2706} |
| `chromeTabsProbedProfiles` | {'int': 2706} |
| `chromeUtilityPssKb` | {'int': 2706} |
| `desktopPssKb` | {'int': 2706} |
| `hostPssKb` | {'int': 2706} |
| `kind` | {'str': 2706} |
| `memAvailableKb` | {'int': 2706} |
| `memTotalKb` | {'int': 2706} |
| `otherPssKb` | {'int': 2706} |
| `processes` | {'int': 2706} |
| `pssFallbackProcesses` | {'int': 2706} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
