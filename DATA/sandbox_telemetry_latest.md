# sandbox_telemetry_parse — 2026-12-06 10:26:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1726727 lines=3828
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3816 |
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
| `chromeBrowserPssKb` | {'int': 3816} |
| `chromeGpuPssKb` | {'int': 3816} |
| `chromeOtherPssKb` | {'int': 3816} |
| `chromeProcesses` | {'int': 3816} |
| `chromeProfiles` | {'int': 3816} |
| `chromeRendererMaxPssKb` | {'int': 3816} |
| `chromeRendererPssKb` | {'int': 3816} |
| `chromeRenderers` | {'int': 3816} |
| `chromeTabs` | {'int': 3816} |
| `chromeTabsProbedProfiles` | {'int': 3816} |
| `chromeUtilityPssKb` | {'int': 3816} |
| `desktopPssKb` | {'int': 3816} |
| `hostPssKb` | {'int': 3816} |
| `kind` | {'str': 3816} |
| `memAvailableKb` | {'int': 3816} |
| `memTotalKb` | {'int': 3816} |
| `otherPssKb` | {'int': 3816} |
| `processes` | {'int': 3816} |
| `pssFallbackProcesses` | {'int': 3816} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
