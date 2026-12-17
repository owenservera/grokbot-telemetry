# sandbox_telemetry_parse — 2026-12-17 22:18:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5179056 lines=11244
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5049 |
| `process_role_sample` | 5049 |
| `store_fuse_start` | 1136 |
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
| `chromeBrowserPssKb` | {'int': 5049} |
| `chromeGpuPssKb` | {'int': 5049} |
| `chromeOtherPssKb` | {'int': 5049} |
| `chromeProcesses` | {'int': 5049} |
| `chromeProfiles` | {'int': 5049} |
| `chromeRendererMaxPssKb` | {'int': 5049} |
| `chromeRendererPssKb` | {'int': 5049} |
| `chromeRenderers` | {'int': 5049} |
| `chromeTabs` | {'int': 5049} |
| `chromeTabsProbedProfiles` | {'int': 5049} |
| `chromeUtilityPssKb` | {'int': 5049} |
| `desktopPssKb` | {'int': 5049} |
| `hostPssKb` | {'int': 5049} |
| `kind` | {'str': 5049} |
| `memAvailableKb` | {'int': 5049} |
| `memTotalKb` | {'int': 5049} |
| `otherPssKb` | {'int': 5049} |
| `processes` | {'int': 5049} |
| `pssFallbackProcesses` | {'int': 5049} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5049} |
| `boundedLogPssKb` | {'int': 5049} |
| `boxNodeOtherPssKb` | {'int': 5049} |
| `cookiePersistPssKb` | {'int': 5049} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5049} |
| `execDaemonWindowProcesses` | {'int': 5049} |
| `execDaemonWindowPssKb` | {'int': 5049} |
| `kind` | {'str': 5049} |
| `playwrightServerPssKb` | {'int': 5049} |
| `playwrightWorkerPssKb` | {'int': 5049} |
| `sandHostPssKb` | {'int': 5049} |
| `sessionSyncPssKb` | {'int': 5049} |
| `supervisorPssKb` | {'int': 5049} |
| `uaGovernorPssKb` | {'int': 5049} |
| `unrecognizedNodeProcesses` | {'int': 5049} |
| `unrecognizedNodePssKb` | {'int': 5049} |
| `webBotAuthPssKb` | {'int': 5049} |
| `windowRouterPssKb` | {'int': 5049} |
| `xfcePanelPssKb` | {'int': 5049} |
| `xvfbPssKb` | {'int': 5049} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1136} |
| `kind` | {'str': 1136} |
| `source` | {'str': 1136} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5049 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
