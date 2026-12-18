# sandbox_telemetry_parse — 2026-12-18 01:12:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5298145 lines=11500
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5165 |
| `process_role_sample` | 5165 |
| `store_fuse_start` | 1160 |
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
| `chromeBrowserPssKb` | {'int': 5165} |
| `chromeGpuPssKb` | {'int': 5165} |
| `chromeOtherPssKb` | {'int': 5165} |
| `chromeProcesses` | {'int': 5165} |
| `chromeProfiles` | {'int': 5165} |
| `chromeRendererMaxPssKb` | {'int': 5165} |
| `chromeRendererPssKb` | {'int': 5165} |
| `chromeRenderers` | {'int': 5165} |
| `chromeTabs` | {'int': 5165} |
| `chromeTabsProbedProfiles` | {'int': 5165} |
| `chromeUtilityPssKb` | {'int': 5165} |
| `desktopPssKb` | {'int': 5165} |
| `hostPssKb` | {'int': 5165} |
| `kind` | {'str': 5165} |
| `memAvailableKb` | {'int': 5165} |
| `memTotalKb` | {'int': 5165} |
| `otherPssKb` | {'int': 5165} |
| `processes` | {'int': 5165} |
| `pssFallbackProcesses` | {'int': 5165} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5165} |
| `boundedLogPssKb` | {'int': 5165} |
| `boxNodeOtherPssKb` | {'int': 5165} |
| `cookiePersistPssKb` | {'int': 5165} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5165} |
| `execDaemonWindowProcesses` | {'int': 5165} |
| `execDaemonWindowPssKb` | {'int': 5165} |
| `kind` | {'str': 5165} |
| `playwrightServerPssKb` | {'int': 5165} |
| `playwrightWorkerPssKb` | {'int': 5165} |
| `sandHostPssKb` | {'int': 5165} |
| `sessionSyncPssKb` | {'int': 5165} |
| `supervisorPssKb` | {'int': 5165} |
| `uaGovernorPssKb` | {'int': 5165} |
| `unrecognizedNodeProcesses` | {'int': 5165} |
| `unrecognizedNodePssKb` | {'int': 5165} |
| `webBotAuthPssKb` | {'int': 5165} |
| `windowRouterPssKb` | {'int': 5165} |
| `xfcePanelPssKb` | {'int': 5165} |
| `xvfbPssKb` | {'int': 5165} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1160} |
| `kind` | {'str': 1160} |
| `source` | {'str': 1160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5165 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
