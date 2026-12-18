# sandbox_telemetry_parse — 2026-12-18 10:37:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5724265 lines=12411
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5583 |
| `process_role_sample` | 5583 |
| `store_fuse_start` | 1235 |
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
| `chromeBrowserPssKb` | {'int': 5583} |
| `chromeGpuPssKb` | {'int': 5583} |
| `chromeOtherPssKb` | {'int': 5583} |
| `chromeProcesses` | {'int': 5583} |
| `chromeProfiles` | {'int': 5583} |
| `chromeRendererMaxPssKb` | {'int': 5583} |
| `chromeRendererPssKb` | {'int': 5583} |
| `chromeRenderers` | {'int': 5583} |
| `chromeTabs` | {'int': 5583} |
| `chromeTabsProbedProfiles` | {'int': 5583} |
| `chromeUtilityPssKb` | {'int': 5583} |
| `desktopPssKb` | {'int': 5583} |
| `hostPssKb` | {'int': 5583} |
| `kind` | {'str': 5583} |
| `memAvailableKb` | {'int': 5583} |
| `memTotalKb` | {'int': 5583} |
| `otherPssKb` | {'int': 5583} |
| `processes` | {'int': 5583} |
| `pssFallbackProcesses` | {'int': 5583} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5583} |
| `boundedLogPssKb` | {'int': 5583} |
| `boxNodeOtherPssKb` | {'int': 5583} |
| `cookiePersistPssKb` | {'int': 5583} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5583} |
| `execDaemonWindowProcesses` | {'int': 5583} |
| `execDaemonWindowPssKb` | {'int': 5583} |
| `kind` | {'str': 5583} |
| `playwrightServerPssKb` | {'int': 5583} |
| `playwrightWorkerPssKb` | {'int': 5583} |
| `sandHostPssKb` | {'int': 5583} |
| `sessionSyncPssKb` | {'int': 5583} |
| `supervisorPssKb` | {'int': 5583} |
| `uaGovernorPssKb` | {'int': 5583} |
| `unrecognizedNodeProcesses` | {'int': 5583} |
| `unrecognizedNodePssKb` | {'int': 5583} |
| `webBotAuthPssKb` | {'int': 5583} |
| `windowRouterPssKb` | {'int': 5583} |
| `xfcePanelPssKb` | {'int': 5583} |
| `xvfbPssKb` | {'int': 5583} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1235} |
| `kind` | {'str': 1235} |
| `source` | {'str': 1235} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5583 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
