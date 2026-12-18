# sandbox_telemetry_parse — 2026-12-18 06:42:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5544068 lines=12028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5406 |
| `process_role_sample` | 5406 |
| `store_fuse_start` | 1206 |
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
| `chromeBrowserPssKb` | {'int': 5406} |
| `chromeGpuPssKb` | {'int': 5406} |
| `chromeOtherPssKb` | {'int': 5406} |
| `chromeProcesses` | {'int': 5406} |
| `chromeProfiles` | {'int': 5406} |
| `chromeRendererMaxPssKb` | {'int': 5406} |
| `chromeRendererPssKb` | {'int': 5406} |
| `chromeRenderers` | {'int': 5406} |
| `chromeTabs` | {'int': 5406} |
| `chromeTabsProbedProfiles` | {'int': 5406} |
| `chromeUtilityPssKb` | {'int': 5406} |
| `desktopPssKb` | {'int': 5406} |
| `hostPssKb` | {'int': 5406} |
| `kind` | {'str': 5406} |
| `memAvailableKb` | {'int': 5406} |
| `memTotalKb` | {'int': 5406} |
| `otherPssKb` | {'int': 5406} |
| `processes` | {'int': 5406} |
| `pssFallbackProcesses` | {'int': 5406} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5406} |
| `boundedLogPssKb` | {'int': 5406} |
| `boxNodeOtherPssKb` | {'int': 5406} |
| `cookiePersistPssKb` | {'int': 5406} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5406} |
| `execDaemonWindowProcesses` | {'int': 5406} |
| `execDaemonWindowPssKb` | {'int': 5406} |
| `kind` | {'str': 5406} |
| `playwrightServerPssKb` | {'int': 5406} |
| `playwrightWorkerPssKb` | {'int': 5406} |
| `sandHostPssKb` | {'int': 5406} |
| `sessionSyncPssKb` | {'int': 5406} |
| `supervisorPssKb` | {'int': 5406} |
| `uaGovernorPssKb` | {'int': 5406} |
| `unrecognizedNodeProcesses` | {'int': 5406} |
| `unrecognizedNodePssKb` | {'int': 5406} |
| `webBotAuthPssKb` | {'int': 5406} |
| `windowRouterPssKb` | {'int': 5406} |
| `xfcePanelPssKb` | {'int': 5406} |
| `xvfbPssKb` | {'int': 5406} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1206} |
| `kind` | {'str': 1206} |
| `source` | {'str': 1206} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5406 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
