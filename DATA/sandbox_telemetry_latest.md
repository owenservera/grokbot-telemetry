# sandbox_telemetry_parse — 2026-12-17 11:30:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4691022 lines=10189
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4574 |
| `process_role_sample` | 4574 |
| `store_fuse_start` | 1031 |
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
| `chromeBrowserPssKb` | {'int': 4574} |
| `chromeGpuPssKb` | {'int': 4574} |
| `chromeOtherPssKb` | {'int': 4574} |
| `chromeProcesses` | {'int': 4574} |
| `chromeProfiles` | {'int': 4574} |
| `chromeRendererMaxPssKb` | {'int': 4574} |
| `chromeRendererPssKb` | {'int': 4574} |
| `chromeRenderers` | {'int': 4574} |
| `chromeTabs` | {'int': 4574} |
| `chromeTabsProbedProfiles` | {'int': 4574} |
| `chromeUtilityPssKb` | {'int': 4574} |
| `desktopPssKb` | {'int': 4574} |
| `hostPssKb` | {'int': 4574} |
| `kind` | {'str': 4574} |
| `memAvailableKb` | {'int': 4574} |
| `memTotalKb` | {'int': 4574} |
| `otherPssKb` | {'int': 4574} |
| `processes` | {'int': 4574} |
| `pssFallbackProcesses` | {'int': 4574} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4574} |
| `boundedLogPssKb` | {'int': 4574} |
| `boxNodeOtherPssKb` | {'int': 4574} |
| `cookiePersistPssKb` | {'int': 4574} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4574} |
| `execDaemonWindowProcesses` | {'int': 4574} |
| `execDaemonWindowPssKb` | {'int': 4574} |
| `kind` | {'str': 4574} |
| `playwrightServerPssKb` | {'int': 4574} |
| `playwrightWorkerPssKb` | {'int': 4574} |
| `sandHostPssKb` | {'int': 4574} |
| `sessionSyncPssKb` | {'int': 4574} |
| `supervisorPssKb` | {'int': 4574} |
| `uaGovernorPssKb` | {'int': 4574} |
| `unrecognizedNodeProcesses` | {'int': 4574} |
| `unrecognizedNodePssKb` | {'int': 4574} |
| `webBotAuthPssKb` | {'int': 4574} |
| `windowRouterPssKb` | {'int': 4574} |
| `xfcePanelPssKb` | {'int': 4574} |
| `xvfbPssKb` | {'int': 4574} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1031} |
| `kind` | {'str': 1031} |
| `source` | {'str': 1031} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4574 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
