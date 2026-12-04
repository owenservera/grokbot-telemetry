# sandbox_telemetry_parse — 2026-12-04 05:56:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=757040 lines=1682
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1672 |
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
| `chromeBrowserPssKb` | {'int': 1672} |
| `chromeGpuPssKb` | {'int': 1672} |
| `chromeOtherPssKb` | {'int': 1672} |
| `chromeProcesses` | {'int': 1672} |
| `chromeProfiles` | {'int': 1672} |
| `chromeRendererMaxPssKb` | {'int': 1672} |
| `chromeRendererPssKb` | {'int': 1672} |
| `chromeRenderers` | {'int': 1672} |
| `chromeTabs` | {'int': 1672} |
| `chromeTabsProbedProfiles` | {'int': 1672} |
| `chromeUtilityPssKb` | {'int': 1672} |
| `desktopPssKb` | {'int': 1672} |
| `hostPssKb` | {'int': 1672} |
| `kind` | {'str': 1672} |
| `memAvailableKb` | {'int': 1672} |
| `memTotalKb` | {'int': 1672} |
| `otherPssKb` | {'int': 1672} |
| `processes` | {'int': 1672} |
| `pssFallbackProcesses` | {'int': 1672} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
