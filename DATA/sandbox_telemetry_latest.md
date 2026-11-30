# sandbox_telemetry_parse — 2026-11-30 22:43:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2056201 lines=4551
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4543 |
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
| `chromeBrowserPssKb` | {'int': 4543} |
| `chromeGpuPssKb` | {'int': 4543} |
| `chromeOtherPssKb` | {'int': 4543} |
| `chromeProcesses` | {'int': 4543} |
| `chromeProfiles` | {'int': 4543} |
| `chromeRendererMaxPssKb` | {'int': 4543} |
| `chromeRendererPssKb` | {'int': 4543} |
| `chromeRenderers` | {'int': 4543} |
| `chromeTabs` | {'int': 4543} |
| `chromeTabsProbedProfiles` | {'int': 4543} |
| `chromeUtilityPssKb` | {'int': 4543} |
| `desktopPssKb` | {'int': 4543} |
| `hostPssKb` | {'int': 4543} |
| `kind` | {'str': 4543} |
| `memAvailableKb` | {'int': 4543} |
| `memTotalKb` | {'int': 4543} |
| `otherPssKb` | {'int': 4543} |
| `processes` | {'int': 4543} |
| `pssFallbackProcesses` | {'int': 4543} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
