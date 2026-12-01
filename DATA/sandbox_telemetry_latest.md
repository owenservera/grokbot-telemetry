# sandbox_telemetry_parse — 2026-12-01 03:16:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2144385 lines=4746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4738 |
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
| `chromeBrowserPssKb` | {'int': 4738} |
| `chromeGpuPssKb` | {'int': 4738} |
| `chromeOtherPssKb` | {'int': 4738} |
| `chromeProcesses` | {'int': 4738} |
| `chromeProfiles` | {'int': 4738} |
| `chromeRendererMaxPssKb` | {'int': 4738} |
| `chromeRendererPssKb` | {'int': 4738} |
| `chromeRenderers` | {'int': 4738} |
| `chromeTabs` | {'int': 4738} |
| `chromeTabsProbedProfiles` | {'int': 4738} |
| `chromeUtilityPssKb` | {'int': 4738} |
| `desktopPssKb` | {'int': 4738} |
| `hostPssKb` | {'int': 4738} |
| `kind` | {'str': 4738} |
| `memAvailableKb` | {'int': 4738} |
| `memTotalKb` | {'int': 4738} |
| `otherPssKb` | {'int': 4738} |
| `processes` | {'int': 4738} |
| `pssFallbackProcesses` | {'int': 4738} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
