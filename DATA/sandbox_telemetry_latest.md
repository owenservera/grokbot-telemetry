# sandbox_telemetry_parse — 2026-11-29 15:17:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1445799 lines=3202
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3194 |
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
| `chromeBrowserPssKb` | {'int': 3194} |
| `chromeGpuPssKb` | {'int': 3194} |
| `chromeOtherPssKb` | {'int': 3194} |
| `chromeProcesses` | {'int': 3194} |
| `chromeProfiles` | {'int': 3194} |
| `chromeRendererMaxPssKb` | {'int': 3194} |
| `chromeRendererPssKb` | {'int': 3194} |
| `chromeRenderers` | {'int': 3194} |
| `chromeTabs` | {'int': 3194} |
| `chromeTabsProbedProfiles` | {'int': 3194} |
| `chromeUtilityPssKb` | {'int': 3194} |
| `desktopPssKb` | {'int': 3194} |
| `hostPssKb` | {'int': 3194} |
| `kind` | {'str': 3194} |
| `memAvailableKb` | {'int': 3194} |
| `memTotalKb` | {'int': 3194} |
| `otherPssKb` | {'int': 3194} |
| `processes` | {'int': 3194} |
| `pssFallbackProcesses` | {'int': 3194} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
