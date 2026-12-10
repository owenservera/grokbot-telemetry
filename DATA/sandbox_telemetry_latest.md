# sandbox_telemetry_parse — 2026-12-10 22:20:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3909221 lines=8655
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8637 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8637} |
| `chromeGpuPssKb` | {'int': 8637} |
| `chromeOtherPssKb` | {'int': 8637} |
| `chromeProcesses` | {'int': 8637} |
| `chromeProfiles` | {'int': 8637} |
| `chromeRendererMaxPssKb` | {'int': 8637} |
| `chromeRendererPssKb` | {'int': 8637} |
| `chromeRenderers` | {'int': 8637} |
| `chromeTabs` | {'int': 8637} |
| `chromeTabsProbedProfiles` | {'int': 8637} |
| `chromeUtilityPssKb` | {'int': 8637} |
| `desktopPssKb` | {'int': 8637} |
| `hostPssKb` | {'int': 8637} |
| `kind` | {'str': 8637} |
| `memAvailableKb` | {'int': 8637} |
| `memTotalKb` | {'int': 8637} |
| `otherPssKb` | {'int': 8637} |
| `processes` | {'int': 8637} |
| `pssFallbackProcesses` | {'int': 8637} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
