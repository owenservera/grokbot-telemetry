# sandbox_telemetry_parse — 2026-12-17 17:08:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4949793 lines=10746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4826 |
| `process_role_sample` | 4826 |
| `store_fuse_start` | 1084 |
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
| `chromeBrowserPssKb` | {'int': 4826} |
| `chromeGpuPssKb` | {'int': 4826} |
| `chromeOtherPssKb` | {'int': 4826} |
| `chromeProcesses` | {'int': 4826} |
| `chromeProfiles` | {'int': 4826} |
| `chromeRendererMaxPssKb` | {'int': 4826} |
| `chromeRendererPssKb` | {'int': 4826} |
| `chromeRenderers` | {'int': 4826} |
| `chromeTabs` | {'int': 4826} |
| `chromeTabsProbedProfiles` | {'int': 4826} |
| `chromeUtilityPssKb` | {'int': 4826} |
| `desktopPssKb` | {'int': 4826} |
| `hostPssKb` | {'int': 4826} |
| `kind` | {'str': 4826} |
| `memAvailableKb` | {'int': 4826} |
| `memTotalKb` | {'int': 4826} |
| `otherPssKb` | {'int': 4826} |
| `processes` | {'int': 4826} |
| `pssFallbackProcesses` | {'int': 4826} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4826} |
| `boundedLogPssKb` | {'int': 4826} |
| `boxNodeOtherPssKb` | {'int': 4826} |
| `cookiePersistPssKb` | {'int': 4826} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4826} |
| `execDaemonWindowProcesses` | {'int': 4826} |
| `execDaemonWindowPssKb` | {'int': 4826} |
| `kind` | {'str': 4826} |
| `playwrightServerPssKb` | {'int': 4826} |
| `playwrightWorkerPssKb` | {'int': 4826} |
| `sandHostPssKb` | {'int': 4826} |
| `sessionSyncPssKb` | {'int': 4826} |
| `supervisorPssKb` | {'int': 4826} |
| `uaGovernorPssKb` | {'int': 4826} |
| `unrecognizedNodeProcesses` | {'int': 4826} |
| `unrecognizedNodePssKb` | {'int': 4826} |
| `webBotAuthPssKb` | {'int': 4826} |
| `windowRouterPssKb` | {'int': 4826} |
| `xfcePanelPssKb` | {'int': 4826} |
| `xvfbPssKb` | {'int': 4826} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1084} |
| `kind` | {'str': 1084} |
| `source` | {'str': 1084} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4826 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
