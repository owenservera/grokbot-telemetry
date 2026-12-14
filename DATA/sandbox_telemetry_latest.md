# sandbox_telemetry_parse — 2026-12-14 15:58:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1711844 lines=3779
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1672 |
| `process_role_sample` | 1672 |
| `store_fuse_start` | 427 |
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

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1672} |
| `boundedLogPssKb` | {'int': 1672} |
| `boxNodeOtherPssKb` | {'int': 1672} |
| `cookiePersistPssKb` | {'int': 1672} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1672} |
| `execDaemonWindowProcesses` | {'int': 1672} |
| `execDaemonWindowPssKb` | {'int': 1672} |
| `kind` | {'str': 1672} |
| `playwrightServerPssKb` | {'int': 1672} |
| `playwrightWorkerPssKb` | {'int': 1672} |
| `sandHostPssKb` | {'int': 1672} |
| `sessionSyncPssKb` | {'int': 1672} |
| `supervisorPssKb` | {'int': 1672} |
| `uaGovernorPssKb` | {'int': 1672} |
| `unrecognizedNodeProcesses` | {'int': 1672} |
| `unrecognizedNodePssKb` | {'int': 1672} |
| `webBotAuthPssKb` | {'int': 1672} |
| `windowRouterPssKb` | {'int': 1672} |
| `xfcePanelPssKb` | {'int': 1672} |
| `xvfbPssKb` | {'int': 1672} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 427} |
| `kind` | {'str': 427} |
| `source` | {'str': 427} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1672 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
