# sandbox_telemetry_parse — 2026-12-18 00:29:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5274440 lines=11448
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5142 |
| `process_role_sample` | 5142 |
| `store_fuse_start` | 1154 |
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
| `chromeBrowserPssKb` | {'int': 5142} |
| `chromeGpuPssKb` | {'int': 5142} |
| `chromeOtherPssKb` | {'int': 5142} |
| `chromeProcesses` | {'int': 5142} |
| `chromeProfiles` | {'int': 5142} |
| `chromeRendererMaxPssKb` | {'int': 5142} |
| `chromeRendererPssKb` | {'int': 5142} |
| `chromeRenderers` | {'int': 5142} |
| `chromeTabs` | {'int': 5142} |
| `chromeTabsProbedProfiles` | {'int': 5142} |
| `chromeUtilityPssKb` | {'int': 5142} |
| `desktopPssKb` | {'int': 5142} |
| `hostPssKb` | {'int': 5142} |
| `kind` | {'str': 5142} |
| `memAvailableKb` | {'int': 5142} |
| `memTotalKb` | {'int': 5142} |
| `otherPssKb` | {'int': 5142} |
| `processes` | {'int': 5142} |
| `pssFallbackProcesses` | {'int': 5142} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5142} |
| `boundedLogPssKb` | {'int': 5142} |
| `boxNodeOtherPssKb` | {'int': 5142} |
| `cookiePersistPssKb` | {'int': 5142} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5142} |
| `execDaemonWindowProcesses` | {'int': 5142} |
| `execDaemonWindowPssKb` | {'int': 5142} |
| `kind` | {'str': 5142} |
| `playwrightServerPssKb` | {'int': 5142} |
| `playwrightWorkerPssKb` | {'int': 5142} |
| `sandHostPssKb` | {'int': 5142} |
| `sessionSyncPssKb` | {'int': 5142} |
| `supervisorPssKb` | {'int': 5142} |
| `uaGovernorPssKb` | {'int': 5142} |
| `unrecognizedNodeProcesses` | {'int': 5142} |
| `unrecognizedNodePssKb` | {'int': 5142} |
| `webBotAuthPssKb` | {'int': 5142} |
| `windowRouterPssKb` | {'int': 5142} |
| `xfcePanelPssKb` | {'int': 5142} |
| `xvfbPssKb` | {'int': 5142} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1154} |
| `kind` | {'str': 1154} |
| `source` | {'str': 1154} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5142 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
