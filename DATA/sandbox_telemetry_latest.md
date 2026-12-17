# sandbox_telemetry_parse — 2026-12-17 10:20:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4633870 lines=10070
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4518 |
| `process_role_sample` | 4518 |
| `store_fuse_start` | 1024 |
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
| `chromeBrowserPssKb` | {'int': 4518} |
| `chromeGpuPssKb` | {'int': 4518} |
| `chromeOtherPssKb` | {'int': 4518} |
| `chromeProcesses` | {'int': 4518} |
| `chromeProfiles` | {'int': 4518} |
| `chromeRendererMaxPssKb` | {'int': 4518} |
| `chromeRendererPssKb` | {'int': 4518} |
| `chromeRenderers` | {'int': 4518} |
| `chromeTabs` | {'int': 4518} |
| `chromeTabsProbedProfiles` | {'int': 4518} |
| `chromeUtilityPssKb` | {'int': 4518} |
| `desktopPssKb` | {'int': 4518} |
| `hostPssKb` | {'int': 4518} |
| `kind` | {'str': 4518} |
| `memAvailableKb` | {'int': 4518} |
| `memTotalKb` | {'int': 4518} |
| `otherPssKb` | {'int': 4518} |
| `processes` | {'int': 4518} |
| `pssFallbackProcesses` | {'int': 4518} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4518} |
| `boundedLogPssKb` | {'int': 4518} |
| `boxNodeOtherPssKb` | {'int': 4518} |
| `cookiePersistPssKb` | {'int': 4518} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4518} |
| `execDaemonWindowProcesses` | {'int': 4518} |
| `execDaemonWindowPssKb` | {'int': 4518} |
| `kind` | {'str': 4518} |
| `playwrightServerPssKb` | {'int': 4518} |
| `playwrightWorkerPssKb` | {'int': 4518} |
| `sandHostPssKb` | {'int': 4518} |
| `sessionSyncPssKb` | {'int': 4518} |
| `supervisorPssKb` | {'int': 4518} |
| `uaGovernorPssKb` | {'int': 4518} |
| `unrecognizedNodeProcesses` | {'int': 4518} |
| `unrecognizedNodePssKb` | {'int': 4518} |
| `webBotAuthPssKb` | {'int': 4518} |
| `windowRouterPssKb` | {'int': 4518} |
| `xfcePanelPssKb` | {'int': 4518} |
| `xvfbPssKb` | {'int': 4518} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1024} |
| `kind` | {'str': 1024} |
| `source` | {'str': 1024} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4518 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
