# sandbox_telemetry_parse — 2026-12-17 14:03:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4813198 lines=10452
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4693 |
| `process_role_sample` | 4693 |
| `store_fuse_start` | 1056 |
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
| `chromeBrowserPssKb` | {'int': 4693} |
| `chromeGpuPssKb` | {'int': 4693} |
| `chromeOtherPssKb` | {'int': 4693} |
| `chromeProcesses` | {'int': 4693} |
| `chromeProfiles` | {'int': 4693} |
| `chromeRendererMaxPssKb` | {'int': 4693} |
| `chromeRendererPssKb` | {'int': 4693} |
| `chromeRenderers` | {'int': 4693} |
| `chromeTabs` | {'int': 4693} |
| `chromeTabsProbedProfiles` | {'int': 4693} |
| `chromeUtilityPssKb` | {'int': 4693} |
| `desktopPssKb` | {'int': 4693} |
| `hostPssKb` | {'int': 4693} |
| `kind` | {'str': 4693} |
| `memAvailableKb` | {'int': 4693} |
| `memTotalKb` | {'int': 4693} |
| `otherPssKb` | {'int': 4693} |
| `processes` | {'int': 4693} |
| `pssFallbackProcesses` | {'int': 4693} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4693} |
| `boundedLogPssKb` | {'int': 4693} |
| `boxNodeOtherPssKb` | {'int': 4693} |
| `cookiePersistPssKb` | {'int': 4693} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4693} |
| `execDaemonWindowProcesses` | {'int': 4693} |
| `execDaemonWindowPssKb` | {'int': 4693} |
| `kind` | {'str': 4693} |
| `playwrightServerPssKb` | {'int': 4693} |
| `playwrightWorkerPssKb` | {'int': 4693} |
| `sandHostPssKb` | {'int': 4693} |
| `sessionSyncPssKb` | {'int': 4693} |
| `supervisorPssKb` | {'int': 4693} |
| `uaGovernorPssKb` | {'int': 4693} |
| `unrecognizedNodeProcesses` | {'int': 4693} |
| `unrecognizedNodePssKb` | {'int': 4693} |
| `webBotAuthPssKb` | {'int': 4693} |
| `windowRouterPssKb` | {'int': 4693} |
| `xfcePanelPssKb` | {'int': 4693} |
| `xvfbPssKb` | {'int': 4693} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1056} |
| `kind` | {'str': 1056} |
| `source` | {'str': 1056} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4693 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
