# sandbox_telemetry_parse — 2026-11-30 07:18:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1755322 lines=3886
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3878 |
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
| `chromeBrowserPssKb` | {'int': 3878} |
| `chromeGpuPssKb` | {'int': 3878} |
| `chromeOtherPssKb` | {'int': 3878} |
| `chromeProcesses` | {'int': 3878} |
| `chromeProfiles` | {'int': 3878} |
| `chromeRendererMaxPssKb` | {'int': 3878} |
| `chromeRendererPssKb` | {'int': 3878} |
| `chromeRenderers` | {'int': 3878} |
| `chromeTabs` | {'int': 3878} |
| `chromeTabsProbedProfiles` | {'int': 3878} |
| `chromeUtilityPssKb` | {'int': 3878} |
| `desktopPssKb` | {'int': 3878} |
| `hostPssKb` | {'int': 3878} |
| `kind` | {'str': 3878} |
| `memAvailableKb` | {'int': 3878} |
| `memTotalKb` | {'int': 3878} |
| `otherPssKb` | {'int': 3878} |
| `processes` | {'int': 3878} |
| `pssFallbackProcesses` | {'int': 3878} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
