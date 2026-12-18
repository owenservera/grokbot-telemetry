# sandbox_telemetry_parse — 2026-12-18 10:57:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5739654 lines=12444
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5598 |
| `process_role_sample` | 5598 |
| `store_fuse_start` | 1238 |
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
| `chromeBrowserPssKb` | {'int': 5598} |
| `chromeGpuPssKb` | {'int': 5598} |
| `chromeOtherPssKb` | {'int': 5598} |
| `chromeProcesses` | {'int': 5598} |
| `chromeProfiles` | {'int': 5598} |
| `chromeRendererMaxPssKb` | {'int': 5598} |
| `chromeRendererPssKb` | {'int': 5598} |
| `chromeRenderers` | {'int': 5598} |
| `chromeTabs` | {'int': 5598} |
| `chromeTabsProbedProfiles` | {'int': 5598} |
| `chromeUtilityPssKb` | {'int': 5598} |
| `desktopPssKb` | {'int': 5598} |
| `hostPssKb` | {'int': 5598} |
| `kind` | {'str': 5598} |
| `memAvailableKb` | {'int': 5598} |
| `memTotalKb` | {'int': 5598} |
| `otherPssKb` | {'int': 5598} |
| `processes` | {'int': 5598} |
| `pssFallbackProcesses` | {'int': 5598} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5598} |
| `boundedLogPssKb` | {'int': 5598} |
| `boxNodeOtherPssKb` | {'int': 5598} |
| `cookiePersistPssKb` | {'int': 5598} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5598} |
| `execDaemonWindowProcesses` | {'int': 5598} |
| `execDaemonWindowPssKb` | {'int': 5598} |
| `kind` | {'str': 5598} |
| `playwrightServerPssKb` | {'int': 5598} |
| `playwrightWorkerPssKb` | {'int': 5598} |
| `sandHostPssKb` | {'int': 5598} |
| `sessionSyncPssKb` | {'int': 5598} |
| `supervisorPssKb` | {'int': 5598} |
| `uaGovernorPssKb` | {'int': 5598} |
| `unrecognizedNodeProcesses` | {'int': 5598} |
| `unrecognizedNodePssKb` | {'int': 5598} |
| `webBotAuthPssKb` | {'int': 5598} |
| `windowRouterPssKb` | {'int': 5598} |
| `xfcePanelPssKb` | {'int': 5598} |
| `xvfbPssKb` | {'int': 5598} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1238} |
| `kind` | {'str': 1238} |
| `source` | {'str': 1238} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5598 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
