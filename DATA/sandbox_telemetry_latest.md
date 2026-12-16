# sandbox_telemetry_parse — 2026-12-16 22:02:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4063545 lines=8850
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3962 |
| `process_role_sample` | 3962 |
| `store_fuse_start` | 916 |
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
| `chromeBrowserPssKb` | {'int': 3962} |
| `chromeGpuPssKb` | {'int': 3962} |
| `chromeOtherPssKb` | {'int': 3962} |
| `chromeProcesses` | {'int': 3962} |
| `chromeProfiles` | {'int': 3962} |
| `chromeRendererMaxPssKb` | {'int': 3962} |
| `chromeRendererPssKb` | {'int': 3962} |
| `chromeRenderers` | {'int': 3962} |
| `chromeTabs` | {'int': 3962} |
| `chromeTabsProbedProfiles` | {'int': 3962} |
| `chromeUtilityPssKb` | {'int': 3962} |
| `desktopPssKb` | {'int': 3962} |
| `hostPssKb` | {'int': 3962} |
| `kind` | {'str': 3962} |
| `memAvailableKb` | {'int': 3962} |
| `memTotalKb` | {'int': 3962} |
| `otherPssKb` | {'int': 3962} |
| `processes` | {'int': 3962} |
| `pssFallbackProcesses` | {'int': 3962} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3962} |
| `boundedLogPssKb` | {'int': 3962} |
| `boxNodeOtherPssKb` | {'int': 3962} |
| `cookiePersistPssKb` | {'int': 3962} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3962} |
| `execDaemonWindowProcesses` | {'int': 3962} |
| `execDaemonWindowPssKb` | {'int': 3962} |
| `kind` | {'str': 3962} |
| `playwrightServerPssKb` | {'int': 3962} |
| `playwrightWorkerPssKb` | {'int': 3962} |
| `sandHostPssKb` | {'int': 3962} |
| `sessionSyncPssKb` | {'int': 3962} |
| `supervisorPssKb` | {'int': 3962} |
| `uaGovernorPssKb` | {'int': 3962} |
| `unrecognizedNodeProcesses` | {'int': 3962} |
| `unrecognizedNodePssKb` | {'int': 3962} |
| `webBotAuthPssKb` | {'int': 3962} |
| `windowRouterPssKb` | {'int': 3962} |
| `xfcePanelPssKb` | {'int': 3962} |
| `xvfbPssKb` | {'int': 3962} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 916} |
| `kind` | {'str': 916} |
| `source` | {'str': 916} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3962 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
