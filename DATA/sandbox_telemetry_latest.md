# sandbox_telemetry_parse — 2026-12-04 16:02:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=953898 lines=2119
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2107 |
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
| `chromeBrowserPssKb` | {'int': 2107} |
| `chromeGpuPssKb` | {'int': 2107} |
| `chromeOtherPssKb` | {'int': 2107} |
| `chromeProcesses` | {'int': 2107} |
| `chromeProfiles` | {'int': 2107} |
| `chromeRendererMaxPssKb` | {'int': 2107} |
| `chromeRendererPssKb` | {'int': 2107} |
| `chromeRenderers` | {'int': 2107} |
| `chromeTabs` | {'int': 2107} |
| `chromeTabsProbedProfiles` | {'int': 2107} |
| `chromeUtilityPssKb` | {'int': 2107} |
| `desktopPssKb` | {'int': 2107} |
| `hostPssKb` | {'int': 2107} |
| `kind` | {'str': 2107} |
| `memAvailableKb` | {'int': 2107} |
| `memTotalKb` | {'int': 2107} |
| `otherPssKb` | {'int': 2107} |
| `processes` | {'int': 2107} |
| `pssFallbackProcesses` | {'int': 2107} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
