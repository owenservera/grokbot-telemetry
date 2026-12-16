# sandbox_telemetry_parse — 2026-12-16 04:02:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3262672 lines=7141
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3181 |
| `process_role_sample` | 3181 |
| `store_fuse_start` | 769 |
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
| `chromeBrowserPssKb` | {'int': 3181} |
| `chromeGpuPssKb` | {'int': 3181} |
| `chromeOtherPssKb` | {'int': 3181} |
| `chromeProcesses` | {'int': 3181} |
| `chromeProfiles` | {'int': 3181} |
| `chromeRendererMaxPssKb` | {'int': 3181} |
| `chromeRendererPssKb` | {'int': 3181} |
| `chromeRenderers` | {'int': 3181} |
| `chromeTabs` | {'int': 3181} |
| `chromeTabsProbedProfiles` | {'int': 3181} |
| `chromeUtilityPssKb` | {'int': 3181} |
| `desktopPssKb` | {'int': 3181} |
| `hostPssKb` | {'int': 3181} |
| `kind` | {'str': 3181} |
| `memAvailableKb` | {'int': 3181} |
| `memTotalKb` | {'int': 3181} |
| `otherPssKb` | {'int': 3181} |
| `processes` | {'int': 3181} |
| `pssFallbackProcesses` | {'int': 3181} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3181} |
| `boundedLogPssKb` | {'int': 3181} |
| `boxNodeOtherPssKb` | {'int': 3181} |
| `cookiePersistPssKb` | {'int': 3181} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3181} |
| `execDaemonWindowProcesses` | {'int': 3181} |
| `execDaemonWindowPssKb` | {'int': 3181} |
| `kind` | {'str': 3181} |
| `playwrightServerPssKb` | {'int': 3181} |
| `playwrightWorkerPssKb` | {'int': 3181} |
| `sandHostPssKb` | {'int': 3181} |
| `sessionSyncPssKb` | {'int': 3181} |
| `supervisorPssKb` | {'int': 3181} |
| `uaGovernorPssKb` | {'int': 3181} |
| `unrecognizedNodeProcesses` | {'int': 3181} |
| `unrecognizedNodePssKb` | {'int': 3181} |
| `webBotAuthPssKb` | {'int': 3181} |
| `windowRouterPssKb` | {'int': 3181} |
| `xfcePanelPssKb` | {'int': 3181} |
| `xvfbPssKb` | {'int': 3181} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 769} |
| `kind` | {'str': 769} |
| `source` | {'str': 769} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3181 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
