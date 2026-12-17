# sandbox_telemetry_parse — 2026-12-17 13:32:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4791595 lines=10405
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4672 |
| `process_role_sample` | 4672 |
| `store_fuse_start` | 1051 |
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
| `chromeBrowserPssKb` | {'int': 4672} |
| `chromeGpuPssKb` | {'int': 4672} |
| `chromeOtherPssKb` | {'int': 4672} |
| `chromeProcesses` | {'int': 4672} |
| `chromeProfiles` | {'int': 4672} |
| `chromeRendererMaxPssKb` | {'int': 4672} |
| `chromeRendererPssKb` | {'int': 4672} |
| `chromeRenderers` | {'int': 4672} |
| `chromeTabs` | {'int': 4672} |
| `chromeTabsProbedProfiles` | {'int': 4672} |
| `chromeUtilityPssKb` | {'int': 4672} |
| `desktopPssKb` | {'int': 4672} |
| `hostPssKb` | {'int': 4672} |
| `kind` | {'str': 4672} |
| `memAvailableKb` | {'int': 4672} |
| `memTotalKb` | {'int': 4672} |
| `otherPssKb` | {'int': 4672} |
| `processes` | {'int': 4672} |
| `pssFallbackProcesses` | {'int': 4672} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4672} |
| `boundedLogPssKb` | {'int': 4672} |
| `boxNodeOtherPssKb` | {'int': 4672} |
| `cookiePersistPssKb` | {'int': 4672} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4672} |
| `execDaemonWindowProcesses` | {'int': 4672} |
| `execDaemonWindowPssKb` | {'int': 4672} |
| `kind` | {'str': 4672} |
| `playwrightServerPssKb` | {'int': 4672} |
| `playwrightWorkerPssKb` | {'int': 4672} |
| `sandHostPssKb` | {'int': 4672} |
| `sessionSyncPssKb` | {'int': 4672} |
| `supervisorPssKb` | {'int': 4672} |
| `uaGovernorPssKb` | {'int': 4672} |
| `unrecognizedNodeProcesses` | {'int': 4672} |
| `unrecognizedNodePssKb` | {'int': 4672} |
| `webBotAuthPssKb` | {'int': 4672} |
| `windowRouterPssKb` | {'int': 4672} |
| `xfcePanelPssKb` | {'int': 4672} |
| `xvfbPssKb` | {'int': 4672} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1051} |
| `kind` | {'str': 1051} |
| `source` | {'str': 1051} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4672 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
