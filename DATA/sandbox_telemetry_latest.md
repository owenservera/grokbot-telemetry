# sandbox_telemetry_parse — 2026-11-30 19:31:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2001497 lines=4430
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4422 |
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
| `chromeBrowserPssKb` | {'int': 4422} |
| `chromeGpuPssKb` | {'int': 4422} |
| `chromeOtherPssKb` | {'int': 4422} |
| `chromeProcesses` | {'int': 4422} |
| `chromeProfiles` | {'int': 4422} |
| `chromeRendererMaxPssKb` | {'int': 4422} |
| `chromeRendererPssKb` | {'int': 4422} |
| `chromeRenderers` | {'int': 4422} |
| `chromeTabs` | {'int': 4422} |
| `chromeTabsProbedProfiles` | {'int': 4422} |
| `chromeUtilityPssKb` | {'int': 4422} |
| `desktopPssKb` | {'int': 4422} |
| `hostPssKb` | {'int': 4422} |
| `kind` | {'str': 4422} |
| `memAvailableKb` | {'int': 4422} |
| `memTotalKb` | {'int': 4422} |
| `otherPssKb` | {'int': 4422} |
| `processes` | {'int': 4422} |
| `pssFallbackProcesses` | {'int': 4422} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
