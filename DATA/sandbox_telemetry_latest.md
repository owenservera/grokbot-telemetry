# sandbox_telemetry_parse — 2026-12-02 09:06:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2703000 lines=5983
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5973 |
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
| `chromeBrowserPssKb` | {'int': 5973} |
| `chromeGpuPssKb` | {'int': 5973} |
| `chromeOtherPssKb` | {'int': 5973} |
| `chromeProcesses` | {'int': 5973} |
| `chromeProfiles` | {'int': 5973} |
| `chromeRendererMaxPssKb` | {'int': 5973} |
| `chromeRendererPssKb` | {'int': 5973} |
| `chromeRenderers` | {'int': 5973} |
| `chromeTabs` | {'int': 5973} |
| `chromeTabsProbedProfiles` | {'int': 5973} |
| `chromeUtilityPssKb` | {'int': 5973} |
| `desktopPssKb` | {'int': 5973} |
| `hostPssKb` | {'int': 5973} |
| `kind` | {'str': 5973} |
| `memAvailableKb` | {'int': 5973} |
| `memTotalKb` | {'int': 5973} |
| `otherPssKb` | {'int': 5973} |
| `processes` | {'int': 5973} |
| `pssFallbackProcesses` | {'int': 5973} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
