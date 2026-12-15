# sandbox_telemetry_parse — 2026-12-15 04:24:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2238607 lines=4918
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2185 |
| `process_role_sample` | 2185 |
| `store_fuse_start` | 540 |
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
| `chromeBrowserPssKb` | {'int': 2185} |
| `chromeGpuPssKb` | {'int': 2185} |
| `chromeOtherPssKb` | {'int': 2185} |
| `chromeProcesses` | {'int': 2185} |
| `chromeProfiles` | {'int': 2185} |
| `chromeRendererMaxPssKb` | {'int': 2185} |
| `chromeRendererPssKb` | {'int': 2185} |
| `chromeRenderers` | {'int': 2185} |
| `chromeTabs` | {'int': 2185} |
| `chromeTabsProbedProfiles` | {'int': 2185} |
| `chromeUtilityPssKb` | {'int': 2185} |
| `desktopPssKb` | {'int': 2185} |
| `hostPssKb` | {'int': 2185} |
| `kind` | {'str': 2185} |
| `memAvailableKb` | {'int': 2185} |
| `memTotalKb` | {'int': 2185} |
| `otherPssKb` | {'int': 2185} |
| `processes` | {'int': 2185} |
| `pssFallbackProcesses` | {'int': 2185} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2185} |
| `boundedLogPssKb` | {'int': 2185} |
| `boxNodeOtherPssKb` | {'int': 2185} |
| `cookiePersistPssKb` | {'int': 2185} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2185} |
| `execDaemonWindowProcesses` | {'int': 2185} |
| `execDaemonWindowPssKb` | {'int': 2185} |
| `kind` | {'str': 2185} |
| `playwrightServerPssKb` | {'int': 2185} |
| `playwrightWorkerPssKb` | {'int': 2185} |
| `sandHostPssKb` | {'int': 2185} |
| `sessionSyncPssKb` | {'int': 2185} |
| `supervisorPssKb` | {'int': 2185} |
| `uaGovernorPssKb` | {'int': 2185} |
| `unrecognizedNodeProcesses` | {'int': 2185} |
| `unrecognizedNodePssKb` | {'int': 2185} |
| `webBotAuthPssKb` | {'int': 2185} |
| `windowRouterPssKb` | {'int': 2185} |
| `xfcePanelPssKb` | {'int': 2185} |
| `xvfbPssKb` | {'int': 2185} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 540} |
| `kind` | {'str': 540} |
| `source` | {'str': 540} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2185 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
