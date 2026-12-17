# sandbox_telemetry_parse — 2026-12-17 01:42:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4241759 lines=9228
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4136 |
| `process_role_sample` | 4136 |
| `store_fuse_start` | 946 |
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
| `chromeBrowserPssKb` | {'int': 4136} |
| `chromeGpuPssKb` | {'int': 4136} |
| `chromeOtherPssKb` | {'int': 4136} |
| `chromeProcesses` | {'int': 4136} |
| `chromeProfiles` | {'int': 4136} |
| `chromeRendererMaxPssKb` | {'int': 4136} |
| `chromeRendererPssKb` | {'int': 4136} |
| `chromeRenderers` | {'int': 4136} |
| `chromeTabs` | {'int': 4136} |
| `chromeTabsProbedProfiles` | {'int': 4136} |
| `chromeUtilityPssKb` | {'int': 4136} |
| `desktopPssKb` | {'int': 4136} |
| `hostPssKb` | {'int': 4136} |
| `kind` | {'str': 4136} |
| `memAvailableKb` | {'int': 4136} |
| `memTotalKb` | {'int': 4136} |
| `otherPssKb` | {'int': 4136} |
| `processes` | {'int': 4136} |
| `pssFallbackProcesses` | {'int': 4136} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4136} |
| `boundedLogPssKb` | {'int': 4136} |
| `boxNodeOtherPssKb` | {'int': 4136} |
| `cookiePersistPssKb` | {'int': 4136} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4136} |
| `execDaemonWindowProcesses` | {'int': 4136} |
| `execDaemonWindowPssKb` | {'int': 4136} |
| `kind` | {'str': 4136} |
| `playwrightServerPssKb` | {'int': 4136} |
| `playwrightWorkerPssKb` | {'int': 4136} |
| `sandHostPssKb` | {'int': 4136} |
| `sessionSyncPssKb` | {'int': 4136} |
| `supervisorPssKb` | {'int': 4136} |
| `uaGovernorPssKb` | {'int': 4136} |
| `unrecognizedNodeProcesses` | {'int': 4136} |
| `unrecognizedNodePssKb` | {'int': 4136} |
| `webBotAuthPssKb` | {'int': 4136} |
| `windowRouterPssKb` | {'int': 4136} |
| `xfcePanelPssKb` | {'int': 4136} |
| `xvfbPssKb` | {'int': 4136} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 946} |
| `kind` | {'str': 946} |
| `source` | {'str': 946} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4136 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
